local __DARKLUA_BUNDLE_MODULES={cache={}::any}do do local function __modImpl()--!nonstrict
-- Core: theme, instance helpers, windows, popups, input, files. Every module builds on this.

local Core = {}

local CloneRef = cloneref or function(Object)
	return Object
end

local function Service(Name)
	return CloneRef(game:GetService(Name))
end

Core.Service = Service
Core.Players = Service("Players")
Core.UserInputService = Service("UserInputService")
Core.RunService = Service("RunService")
Core.TweenService = Service("TweenService")
Core.HttpService = Service("HttpService")
Core.LocalPlayer = Core.Players.LocalPlayer

-- Theme ----------------------------------------------------------------------
Core.Theme = {
	Background = Color3.fromRGB(23, 23, 23),
	ConsoleBody = Color3.fromRGB(17, 17, 17),
	ConsoleTab = Color3.fromRGB(26, 26, 26),
	SliderTrack = Color3.fromRGB(23, 23, 23),
	Element = Color3.fromRGB(26, 26, 26),
	SectionBox = Color3.fromRGB(17, 17, 17),
	Text = Color3.fromRGB(180, 180, 180),
	HoveredElement = Color3.fromRGB(36, 36, 36),
	Inline = Color3.fromRGB(30, 30, 30),
	Accent = Color3.fromRGB(215, 224, 240),
	Outline1 = Color3.fromRGB(35, 35, 35),
	Outline2 = Color3.fromRGB(30, 30, 30),
	Outline3 = Color3.fromRGB(12, 12, 12),
	InactiveText = Color3.fromRGB(115, 115, 115),
	TitleText = Color3.fromRGB(225, 225, 225),
	Friendly = Color3.fromRGB(90, 205, 110),
	Enemy = Color3.fromRGB(230, 75, 75),
}

-- Order used by the Theming list: { ThemeKey, Display Name }
Core.ThemeOrder = {
	{ "ConsoleBody", "Console Body" },
	{ "ConsoleTab", "Console Tab" },
	{ "SliderTrack", "Slider Track" },
	{ "Element", "Element" },
	{ "SectionBox", "Section Box" },
	{ "Text", "Text" },
	{ "HoveredElement", "Hovered Element" },
	{ "Inline", "Inline" },
	{ "Accent", "Accent" },
	{ "Outline1", "Outline 1" },
	{ "Outline3", "Outline 3" },
	{ "InactiveText", "Inactive Text" },
	{ "Outline2", "Outline 2" },
	{ "Background", "Background" },
}

Core.TextSize = 15
Core.TextOffset = -2 -- Roboto Mono sits low in its line; lifts text to the reference position.
Core.Animation = { Time = 0.3, Style = "Exponential", Direction = "Out" }
Core.Flags = {} -- Flag -> current value
Core.Options = {} -- Flag -> { Get = function, Set = function }
Core.Folder = "unnamed"
Core.Unloaded = false

local Connections = {}
local UnloadCallbacks = {}
local ThemeBindings = {} -- Instance -> { Property -> ThemeKey }
local Destroying = {}

function Core.Connect(Signal, Callback)
	local Connection = Signal:Connect(Callback)
	table.insert(Connections, Connection)
	return Connection
end

function Core.OnUnload(Callback)
	table.insert(UnloadCallbacks, Callback)
end

function Core.Bind(Object, Property, ThemeKey)
	local Entry = ThemeBindings[Object]
	if not Entry then
		Entry = {}
		ThemeBindings[Object] = Entry
		Destroying[Object] = Object.Destroying:Connect(function()
			ThemeBindings[Object] = nil
			Destroying[Object] = nil
		end)
	end
	Entry[Property] = ThemeKey
	Object[Property] = Core.Theme[ThemeKey]
end

-- Stops theming a property that will be set directly from now on.
function Core.Unbind(Object, Property)
	local Entry = ThemeBindings[Object]
	if Entry then
		Entry[Property] = nil
	end
end

function Core.SetThemeColor(ThemeKey, Color)
	Core.Theme[ThemeKey] = Color
	for Object, Entry in ThemeBindings do
		for Property, Key in Entry do
			if Key == ThemeKey then
				Object[Property] = Color
			end
		end
	end
end

-- Instances ------------------------------------------------------------------
function Core.Create(ClassName, Properties, Children)
	local Object = Instance.new(ClassName)
	if Object:IsA("GuiObject") then
		Object.BorderSizePixel = 0
	end
	if Object:IsA("GuiButton") then
		Object.AutoButtonColor = false
	end
	local Parent
	if Properties then
		for Property, Value in Properties do
			if Property == "Parent" then
				Parent = Value
			else
				Object[Property] = Value
			end
		end
	end
	if Children then
		for _, Child in Children do
			Child.Parent = Object
		end
	end
	if Parent then
		Object.Parent = Parent
	end
	return Object
end

local Tweens = {} -- Object -> { Property -> running tween }

-- Animates panel fills, lines and containers. Text and icons are never faded, scaled or resized.
-- Time defaults to the menu's Tweening Speed; 0 applies the goal at once.
function Core.Tween(Object, Goal, Time)
	local Running = Tweens[Object]
	if not Running then
		Running = {}
		Tweens[Object] = Running
	end
	for Property in Goal do
		if Running[Property] then
			Running[Property]:Cancel()
			Running[Property] = nil
		end
	end
	Time = math.min(Time or Core.Animation.Time, Core.Animation.Time)
	if Time <= 0 then
		for Property, Value in Goal do
			Object[Property] = Value
		end
		return nil
	end
	-- An unknown easing name (from a damaged config) falls back instead of breaking every animation.
	local Found, Style, Direction = pcall(function()
		return Enum.EasingStyle[Core.Animation.Style], Enum.EasingDirection[Core.Animation.Direction]
	end)
	if not Found then
		Style, Direction = Enum.EasingStyle.Exponential, Enum.EasingDirection.Out
	end
	local Tween = Core.TweenService:Create(Object, TweenInfo.new(Time, Style, Direction), Goal)
	Tween:Play()
	for Property in Goal do
		Running[Property] = Tween
	end
	task.delay(Time, function()
		for Property in Goal do
			if Running[Property] == Tween then
				Running[Property] = nil
			end
		end
		if not next(Running) and Tweens[Object] == Running then
			Tweens[Object] = nil
		end
	end)
	return Tween
end

-- Tween a themed property to another theme colour and keep it bound to that key.
function Core.TweenTheme(Object, Property, ThemeKey)
	local Current = Object[Property]
	Core.Bind(Object, Property, ThemeKey)
	local Target = Core.Theme[ThemeKey]
	Object[Property] = Current
	Core.Tween(Object, { [Property] = Target })
end

local Unrolling = {} -- Frame -> token of the running animation

function Core.IsUnrolling(Frame)
	return Unrolling[Frame] ~= nil
end

-- Rolls a clipping container open or closed. Its contents must not be sized relative to
-- its height, so nothing inside moves or stretches; it is only revealed.
function Core.Unroll(Frame, Width, Height, Open, OnDone)
	local Token = {}
	Unrolling[Frame] = Token
	Frame.ClipsDescendants = true
	if Open and not Frame.Visible then
		Frame.Size = UDim2.fromOffset(Width, 0)
		Frame.Visible = true
	end
	local Time = Core.Animation.Time
	local function Finish()
		if Unrolling[Frame] ~= Token then
			return
		end
		Unrolling[Frame] = nil
		if not Open then
			Frame.Visible = false
		end
		-- Through Tween with no time, so a still-running roll is cancelled first.
		Core.Tween(Frame, { Size = UDim2.fromOffset(Width, Height) }, 0)
		if OnDone then
			OnDone()
		end
	end
	if Time <= 0 then
		Finish()
		return
	end
	Core.Tween(Frame, { Size = UDim2.fromOffset(Width, Open and Height or 0) })
	task.delay(Time, Finish)
end

-- Vertical shade multiplied over a themed background (white at top to grey at bottom).
function Core.Shade(Object, Bottom, Rotation)
	return Core.Create("UIGradient", {
		Rotation = Rotation or 90,
		Color = ColorSequence.new(Color3.new(1, 1, 1), Color3.fromRGB(Bottom or 200, Bottom or 200, Bottom or 200)),
		Parent = Object,
	})
end

-- A 1px bordered box. Returns Outer (position/size it) and Fill (parent children here;
-- Fill's origin is 1px inside Outer). Shade = false for a flat fill.
function Core.Box(Parent, Options)
	local Outer = Core.Create("Frame", {
		Name = Options.Name or "Box",
		Position = Options.Position or UDim2.new(),
		Size = Options.Size or UDim2.fromScale(1, 1),
		LayoutOrder = Options.LayoutOrder or 0,
		ZIndex = Options.ZIndex or 1,
	})
	Core.Bind(Outer, "BackgroundColor3", Options.Border or "Outline1")
	local Fill = Core.Create("Frame", {
		Name = "Fill",
		Position = UDim2.fromOffset(1, 1),
		Size = UDim2.new(1, -2, 1, -2),
		Parent = Outer,
	})
	Core.Bind(Fill, "BackgroundColor3", Options.Color or "Element")
	if Options.Shade ~= false then
		Core.Shade(Fill, Options.Shade)
	end
	Outer.Parent = Parent
	return Outer, Fill
end

-- Font: the built-in Roboto Mono, matching the reference.
local FontFamily = "rbxasset://fonts/families/RobotoMono.json"
local Fonts = {}

function Core.GetFont(Bold)
	local Key = Bold and "Bold" or "Regular"
	if not Fonts[Key] then
		Fonts[Key] = Font.new(FontFamily, Enum.FontWeight[Key])
	end
	return Fonts[Key]
end

-- Picks the TextSize whose characters are 7px wide on this client, like the reference.
local function CalibrateTextSize()
	local Best, BestError
	pcall(function()
		local TextService = Service("TextService")
		for Size = 13, 16 do
			local Params = Instance.new("GetTextBoundsParams")
			Params.Text = string.rep("M", 20)
			Params.Font = Core.GetFont()
			Params.Size = Size
			Params.Width = 1000
			local Error = math.abs(TextService:GetTextBoundsAsync(Params).X - 140)
			if not BestError or Error < BestError then
				Best, BestError = Size, Error
			end
		end
	end)
	Core.TextSize = Best or Core.TextSize
end

-- Writes an embedded file into the executor workspace once, then reuses it.
-- Returns an asset id, or nil outside an executor.
function Core.GetAsset(FileName, Base64Data)
	if not (writefile and getcustomasset) then
		return nil
	end
	local Success, Result = pcall(function()
		local Decode = (crypt and (crypt.base64decode or (crypt.base64 and crypt.base64.decode)))
			or base64_decode
			or base64decode
		if makefolder and not (isfolder and isfolder(Core.Folder)) then
			makefolder(Core.Folder)
		end
		if makefolder and not (isfolder and isfolder(Core.Folder .. "/assets")) then
			makefolder(Core.Folder .. "/assets")
		end
		local Path = Core.Folder .. "/assets/" .. FileName
		local Data = Decode(Base64Data)
		if not (isfile and readfile and isfile(Path) and readfile(Path) == Data) then
			writefile(Path, Data)
		end
		return getcustomasset(Path)
	end)
	if Success then
		return Result
	end
	return nil
end

-- Text label. Options: Text, Color (theme key), Position, Size, AlignX ("Left"|"Center"|"Right"),
-- AlignY, Bold, Truncate, RichText, Name, LayoutOrder, ZIndex, TextSize.
function Core.Label(Parent, Options)
	local Position = Options.Position or UDim2.new()
	local Properties = {
		Name = Options.Name or "Label",
		BackgroundTransparency = 1,
		Position = Position + UDim2.fromOffset(0, Core.TextOffset),
		Size = Options.Size or UDim2.fromScale(1, 1),
		FontFace = Core.GetFont(Options.Bold),
		TextSize = Options.TextSize or Core.TextSize,
		Text = Options.Text or "",
		RichText = Options.RichText or false,
		TextXAlignment = Enum.TextXAlignment[Options.AlignX or "Left"],
		TextYAlignment = Enum.TextYAlignment[Options.AlignY or "Center"],
		TextTruncate = Options.Truncate and Enum.TextTruncate.AtEnd or Enum.TextTruncate.None,
		TextStrokeTransparency = 0.6,
		LayoutOrder = Options.LayoutOrder or 0,
		ZIndex = Options.ZIndex or 1,
	}
	local Label = Core.Create("TextLabel", Properties)
	Core.Bind(Label, "TextColor3", Options.Color or "Text")
	Label.Parent = Parent
	return Label
end

-- Pixel width of a string in the UI font (7px per character).
function Core.TextWidth(Text)
	return utf8.len(Text) * 7
end

-- Invisible click target covering Parent.
function Core.Button(Parent, Options)
	Options = Options or {}
	return Core.Create("TextButton", {
		Name = Options.Name or "Hit",
		BackgroundTransparency = 1,
		Text = "",
		Position = Options.Position or UDim2.new(),
		Size = Options.Size or UDim2.fromScale(1, 1),
		ZIndex = Options.ZIndex or 5,
		Parent = Parent,
	})
end

-- Recolour Target while the pointer is over Trigger.
function Core.Hover(Trigger, Target, NormalKey, HoverKey)
	Trigger.MouseEnter:Connect(function()
		Core.TweenTheme(Target, "BackgroundColor3", HoverKey or "HoveredElement")
	end)
	Trigger.MouseLeave:Connect(function()
		Core.TweenTheme(Target, "BackgroundColor3", NormalKey or "Element")
	end)
end

-- Screen ---------------------------------------------------------------------
local function GuiParent()
	if gethui then
		return gethui()
	end
	local Success, CoreGui = pcall(function()
		local Gui = Service("CoreGui")
		local Probe = Instance.new("Folder")
		Probe.Parent = Gui
		Probe:Destroy()
		return Gui
	end)
	if Success then
		return CoreGui
	end
	return Core.LocalPlayer:WaitForChild("PlayerGui")
end

function Core.Init()
	if Core.Gui then
		return
	end
	CalibrateTextSize()
	if Core.Unloaded then
		return
	end
	Core.Gui = Core.Create("ScreenGui", {
		Name = "Unnamed",
		IgnoreGuiInset = true,
		ResetOnSpawn = false,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
		DisplayOrder = 100,
		Parent = GuiParent(),
	})
	-- Root holds everything that hides with the menu key; Hud stays on screen.
	local function Layer(Name, ZIndex)
		return Core.Create("Frame", {
			Name = Name,
			BackgroundTransparency = 1,
			Size = UDim2.fromScale(1, 1),
			ZIndex = ZIndex,
			Parent = Core.Gui,
		})
	end
	Core.Backdrop = Layer("Backdrop", 1)
	Core.Root = Layer("Root", 2)
	Core.Hud = Layer("Hud", 3)
	Core.Overlay = Layer("Overlay", 4)

	Core.Connect(Core.UserInputService.InputBegan, function(Input)
		local Popup = Core.Popup
		if not Popup then
			return
		end
		if Input.KeyCode == Enum.KeyCode.Escape then
			Core.ClosePopup()
		elseif
			Input.UserInputType == Enum.UserInputType.MouseButton1
			or Input.UserInputType == Enum.UserInputType.Touch
		then
			if not Core.IsOver(Popup.Frame, Input.Position) and not Core.IsOver(Popup.Anchor, Input.Position) then
				Core.ClosePopup()
			end
		end
	end)
	Core.Connect(Core.RunService.RenderStepped, function()
		local Popup = Core.Popup
		if not Popup then
			return
		end
		if not Core.IsShown(Popup.Anchor) then
			Core.ClosePopup()
		elseif Popup.Anchor.AbsolutePosition ~= Popup.Origin then
			Core.ClosePopup()
		end
	end)
end

function Core.IsOver(Object, Position)
	local Origin, Size = Object.AbsolutePosition, Object.AbsoluteSize
	return Position.X >= Origin.X
		and Position.Y >= Origin.Y
		and Position.X < Origin.X + Size.X
		and Position.Y < Origin.Y + Size.Y
end

-- Visible up the whole chain and not scrolled out of a clipping ancestor.
function Core.IsShown(Object)
	local Current = Object
	local Center = Object.AbsolutePosition + Object.AbsoluteSize / 2
	while Current and Current:IsA("GuiObject") do
		if not Current.Visible then
			return false
		end
		if Current ~= Object and Current.ClipsDescendants and not Core.IsOver(Current, Center) then
			return false
		end
		Current = Current.Parent
	end
	return Current ~= nil
end

-- Popups (dropdown lists, colour pickers). One at a time, parented to the overlay,
-- placed under Anchor. Returns Fill frame of the popup box.
function Core.OpenPopup(Anchor, Width, Height, OnClose)
	Core.ClosePopup()
	local Position = Anchor.AbsolutePosition - Core.Gui.AbsolutePosition
	local Screen = Core.Gui.AbsoluteSize
	local X = math.clamp(Position.X, 0, math.max(Screen.X - Width, 0))
	local Y = Position.Y + Anchor.AbsoluteSize.Y + 2
	if Y + Height > Screen.Y then
		Y = math.max(Position.Y - Height - 2, 0)
	end
	local Frame, Fill = Core.Box(Core.Overlay, {
		Name = "Popup",
		Position = UDim2.fromOffset(math.floor(X), math.floor(Y)),
		Size = UDim2.fromOffset(math.floor(Width), math.floor(Height)),
		Border = "Outline1",
		Color = "Element",
		Shade = false,
	})
	Frame.Active = true
	Core.Surface(Frame, Fill, 3)
	Fill.Size = UDim2.fromOffset(math.floor(Width) - 2, math.floor(Height) - 2)
	Frame.Visible = false
	Core.Unroll(Frame, math.floor(Width), math.floor(Height), true)
	Core.Popup = { Frame = Frame, Anchor = Anchor, Origin = Anchor.AbsolutePosition, OnClose = OnClose, Height = math.floor(Height) }
	return Fill, Frame
end

function Core.ClosePopup()
	local Popup = Core.Popup
	if not Popup then
		return
	end
	Core.Popup = nil
	local Frame = Popup.Frame
	pcall(function()
		Frame.Interactable = false
	end)
	Core.Unroll(Frame, Frame.Size.X.Offset, Popup.Height, false, function()
		Frame:Destroy()
	end)
	if Popup.OnClose then
		Popup.OnClose()
	end
end

-- Surfaces are the solid panels (windows, popups, HUD boxes). Layer: 1 Root, 2 Hud, 3 Overlay.
local Surfaces = {}

-- Blocks clicks and drags from reaching anything under Frame. Content goes inside Fill.
function Core.Surface(Frame, Fill, Layer)
	Core.Create("TextButton", {
		Name = "Sink",
		Text = "",
		BackgroundTransparency = 1,
		Size = UDim2.fromScale(1, 1),
		ZIndex = 0,
		Parent = Fill,
	})
	table.insert(Surfaces, { Frame = Frame, Layer = Layer })
end

-- False when a panel above Object's own panel lies under Position. GUI InputBegan fires
-- for covered objects too, so drags must check this themselves.
function Core.IsTopmost(Object, Position)
	local Top
	for Index = #Surfaces, 1, -1 do
		local Surface = Surfaces[Index]
		local Frame = Surface.Frame
		if not Frame.Parent then
			table.remove(Surfaces, Index)
		elseif Frame.Visible and Frame.Parent.Visible and Core.IsOver(Frame, Position) then
			if
				not Top
				or Surface.Layer > Top.Layer
				or (Surface.Layer == Top.Layer and Frame.ZIndex > Top.Frame.ZIndex)
			then
				Top = Surface
			end
		end
	end
	return Top == nil or Object == Top.Frame or Object:IsDescendantOf(Top.Frame)
end

-- Mouse/touch dragging. OnBegin(Position) may return false to refuse. OnMove(Position, Delta).
-- Visible all the way up; a drag ends if its handle gets hidden.
function Core.IsVisibleChain(Object)
	local Current = Object
	while Current and Current:IsA("GuiObject") do
		if not Current.Visible then
			return false
		end
		Current = Current.Parent
	end
	return true
end

function Core.MouseReleased()
	local Success, Pressed = pcall(function()
		return Core.UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton1)
	end)
	return Success and Pressed == false
end

function Core.Drag(Handle, OnBegin, OnMove, OnEnd, Source)
	local Active, Start, Pressed = false, nil, nil
	local function IsPress(Input)
		return Input.UserInputType == Enum.UserInputType.MouseButton1 or Input.UserInputType == Enum.UserInputType.Touch
	end
	local function Stop()
		if Active then
			Active = false
			if OnEnd then
				OnEnd()
			end
		end
	end
	local function Began(Input)
		if not IsPress(Input) or not Core.IsTopmost(Handle, Input.Position) then
			return
		end
		if OnBegin and OnBegin(Input.Position, Input) == false then
			return
		end
		Active, Start, Pressed = true, Input.Position, Input
		if OnMove then
			OnMove(Input.Position, Vector3.zero)
		end
	end
	if Source then
		Core.Connect(Source, Began)
	else
		Handle.InputBegan:Connect(Began)
	end
	Core.Connect(Core.UserInputService.InputChanged, function(Input)
		if
			Active
			and (Input.UserInputType == Enum.UserInputType.MouseMovement or Input == Pressed)
		then
			local Lost = Input.UserInputType == Enum.UserInputType.MouseMovement
				and Pressed.UserInputType == Enum.UserInputType.MouseButton1
				and Core.MouseReleased()
			if Lost or not Core.IsVisibleChain(Handle) then
				Stop()
				return
			end
			if OnMove then
				OnMove(Input.Position, Input.Position - Start)
			end
		end
	end)
	Core.Connect(Core.UserInputService.InputEnded, function(Input)
		if Active and IsPress(Input) and (Input.UserInputType ~= Enum.UserInputType.Touch or Input == Pressed) then
			Active = false
			if OnEnd then
				OnEnd()
			end
		end
	end)
	pcall(function()
		Core.Connect(Core.UserInputService.WindowFocusReleased, Stop)
	end)
end

-- Pulls a panel of the given size back inside the screen.
function Core.Clamp(Frame, Width, Height)
	local Screen = Core.Gui.AbsoluteSize
	if Screen.X <= 0 or Screen.Y <= 0 then
		return
	end
	local Position = Frame.Position
	local X = Position.X.Scale * Screen.X + Position.X.Offset
	local Y = Position.Y.Scale * Screen.Y + Position.Y.Offset
	local NewX = math.clamp(X, 0, math.max(Screen.X - Width, 0))
	local NewY = math.clamp(Y, 0, math.max(Screen.Y - Height, 0))
	if NewX ~= X or NewY ~= Y then
		Frame.Position = UDim2.new(
			Position.X.Scale,
			math.floor(Position.X.Offset + NewX - X),
			Position.Y.Scale,
			math.floor(Position.Y.Offset + NewY - Y)
		)
	end
end

-- True when nothing clickable or scrollable inside Panel lies under Position.
function Core.IsBlank(Panel, Position, Touch)
	for _, Object in Panel:GetDescendants() do
		local Blocks = Object:IsA("GuiButton") or Object:IsA("TextBox")
		if Object:IsA("ScrollingFrame") then
			local Edge = Object.AbsolutePosition.X + Object.AbsoluteSize.X - math.max(Object.ScrollBarThickness, 6)
			local Scrolls = Object.CanvasSize.Y.Offset > Object.AbsoluteSize.Y
			Blocks = Touch or (Scrolls and Position.X >= Edge)
		end
		if
			Blocks
			and Object.Name ~= "Sink"
			and Core.IsOver(Object, Position)
			and Core.IsShown(Object)
		then
			return false
		end
	end
	return true
end

-- Drags Frame by Handle and keeps it on screen. Small jitters don't count as a drag:
-- read State.Moved to tell a drag from a click. Options: CanBegin(Position), OnBegin, OnMoved.
function Core.Movable(Handle, Frame, Options)
	Options = Options or {}
	local State = Options.State or { Moved = false }
	local Origin, Corner
	Core.Drag(Handle, function(Position, Input)
		State.Moved = false
		if Options.CanBegin and not Options.CanBegin(Position, Input) then
			return false
		end
		Origin = Frame.Position
		Corner = Frame.AbsolutePosition - Core.Gui.AbsolutePosition
		if Options.OnBegin then
			Options.OnBegin()
		end
		return true
	end, function(_, Delta)
		if not State.Moved and math.abs(Delta.X) < 4 and math.abs(Delta.Y) < 4 then
			return
		end
		State.Moved = true
		local Screen, Size = Core.Gui.AbsoluteSize, Frame.AbsoluteSize
		-- Leave at least a grabbable strip on screen.
		local X = math.clamp(Corner.X + Delta.X, math.min(40 - Size.X, 0), math.max(Screen.X - 40, 0))
		local Y = math.clamp(Corner.Y + Delta.Y, 0, math.max(Screen.Y - 30, 0))
		Frame.Position = UDim2.new(
			Origin.X.Scale,
			Origin.X.Offset + math.floor(X - Corner.X),
			Origin.Y.Scale,
			Origin.Y.Offset + math.floor(Y - Corner.Y)
		)
		if Options.OnMoved then
			Options.OnMoved()
		end
	end, nil, Options.Source)
	return State
end

-- Windows --------------------------------------------------------------------
Core.Windows = {}
local TopZ = 1

-- Options: Name, Title, X, Y, Width, Height, TitleIcon (asset id, 18x10), Parent.
-- Returns Window { Name, Frame, Body, Title, RightText, Visible, SetVisible(Bool), SetTitle(Text) }.
-- Body is everything under the 30px title bar (Width - 2 wide, Height - 31 tall).
function Core.Window(Options)
	Core.Init()
	local Width, Height = Options.Width, Options.Height
	local Frame, Fill = Core.Box(Options.Parent or Core.Root, {
		Name = Options.Name,
		Position = UDim2.fromOffset(Options.X, Options.Y),
		Size = UDim2.fromOffset(Width, Height),
		Border = "Outline3",
		Color = "Background",
		Shade = false,
	})
	Frame.Active = true
	Frame.ClipsDescendants = true

	local TitleBar = Core.Create("Frame", { Name = "TitleBar", Size = UDim2.new(1, 0, 0, 30), Active = true, Parent = Fill })
	Core.Bind(TitleBar, "BackgroundColor3", "Background")
	Core.Shade(TitleBar, 185)
	local Accent = Core.Create("Frame", {
		Name = "AccentLine",
		Position = UDim2.fromOffset(1, 0),
		Size = UDim2.new(1, -2, 0, 2),
		ZIndex = 3,
		Parent = Fill,
	})
	Core.Bind(Accent, "BackgroundColor3", "Accent")
	Accent.BackgroundTransparency = 0.2
	Core.Shade(Accent, 215, 0)

	local TextX = 8
	if Options.TitleIcon then
		local Icon = Core.Create("ImageLabel", {
			Name = "Icon",
			BackgroundTransparency = 1,
			Position = UDim2.fromOffset(11, 11),
			Size = UDim2.fromOffset(18, 10),
			Image = Options.TitleIcon,
			Parent = TitleBar,
		})
		Core.Bind(Icon, "ImageColor3", "TitleText")
		TextX = 35
	end
	local Title = Core.Label(TitleBar, {
		Name = "Title",
		Truncate = true,
		Text = Options.Title or Options.Name,
		Color = "TitleText",
		Bold = true,
		Position = UDim2.fromOffset(TextX, 11),
		Size = UDim2.new(1, -TextX - 10, 0, 14),
	})
	local RightText = Core.Label(TitleBar, {
		Name = "RightText",
		Color = "InactiveText",
		AlignX = "Right",
		Position = UDim2.fromOffset(9, 11),
		Size = UDim2.new(1, -18, 0, 14),
	})
	local Body = Core.Create("Frame", {
		Name = "Body",
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(0, 30),
		Size = UDim2.fromOffset(Width - 2, Height - 32),
		Parent = Fill,
	})

	Core.Surface(Frame, Fill, 1)
	local Window = { Name = Options.Name, Frame = Frame, Body = Body, Title = Title, RightText = RightText, Visible = true }
	Window.Width, Window.Height = Width, Height
	-- Animate rolls the window without changing whether it counts as open (used by the menu key).
	function Window.Animate(Open)
		Core.Unroll(Frame, Window.Width, Window.Height, Open)
	end
	function Window.SetVisible(Visible)
		if Window.Visible == Visible then
			return
		end
		Window.Visible = Visible
		Window.Animate(Visible)
		if not Visible then
			Core.ClosePopup()
		end
	end
	function Window.Resize(NewHeight)
		Window.Height = NewHeight
		Frame.Size = UDim2.fromOffset(Window.Width, NewHeight)
		Body.Size = UDim2.fromOffset(Window.Width - 2, NewHeight - 32)
	end
	function Window.SetTitle(Text)
		Title.Text = Text
	end
	function Window.Focus()
		TopZ += 1
		Frame.ZIndex = TopZ
	end

	-- Press anywhere raises the window; dragging a blank part (or the title) moves it.
	-- Decided from UserInputService, as lists and controls swallow GUI input events.
	Core.Movable(Frame, Frame, {
		Source = Core.UserInputService.InputBegan,
		CanBegin = function(Position, Input)
			if not (Core.IsVisibleChain(Frame) and Core.IsOver(Frame, Position)) then
				return false
			end
			Window.Focus()
			if not Core.IsBlank(Frame, Position, Input.UserInputType == Enum.UserInputType.Touch) then
				return false
			end
			Core.ClosePopup()
			return true
		end,
	})

	Core.Windows[Options.Name] = Window
	return Window
end

-- Log ------------------------------------------------------------------------
Core.LogHistory = {}
local LogListeners = {}

function Core.Log(Kind, Message) -- Kind: "Output" | "Info" | "Warning" | "Error"
	local Entry = { Time = os.date("%H:%M:%S"), Kind = Kind, Message = tostring(Message) }
	table.insert(Core.LogHistory, Entry)
	if #Core.LogHistory > 200 then
		table.remove(Core.LogHistory, 1)
	end
	for _, Listener in LogListeners do
		task.spawn(Listener, Entry)
	end
end

function Core.OnLog(Callback)
	table.insert(LogListeners, Callback)
end

function Core.Unload()
	if Core.Unloaded then
		return
	end
	Core.Unloaded = true
	Core.ClosePopup()
	for _, Callback in UnloadCallbacks do
		pcall(Callback)
	end
	for _, Connection in Connections do
		Connection:Disconnect()
	end
	for _, Connection in Destroying do
		Connection:Disconnect()
	end
	table.clear(Connections)
	table.clear(Destroying)
	table.clear(ThemeBindings)
	table.clear(LogListeners)
	if Core.Gui then
		Core.Gui:Destroy()
	end
end

return Core
end function __DARKLUA_BUNDLE_MODULES.a():typeof(__modImpl())local v=__DARKLUA_BUNDLE_MODULES.cache.a if not v then v={c=__modImpl()}__DARKLUA_BUNDLE_MODULES.cache.a=v end return v.c end end do local function __modImpl()--!nonstrict
-- Phosphor icons (MIT), white on transparent, each at its on-screen size.
-- Generated by tools/make_icons.py; do not edit by hand.


local Icons = {
	Home = "iVBORw0KGgoAAAANSUhEUgAAABQAAAAWCAYAAADAQbwGAAAA+ElEQVR4nOWVPQ7CMAyFX0qREGfgcrB2YkPduAxcjImfFSGgNYp4AWOlbgfEgqXoybHzyUmdNIgIvmnFV2n4MbCkrgGcqXo+byKSGyW1lqfdqbWJww4PtlKwVkFXHhQdsCUX3wgTavSF8SwUyhlTK1OZNl1pZdYhV+HcgeWgC6/CBGscmIY2OWhQN6VhG8WJMKDlUl4LYGR7zSZpX9/NoOKBsSLXvDbZm7NxeEBr8YbslD8DMIVn8j5QbanfNiISz3lC3Zp4shen73G48pxa6qUnHxrY9TAG5qWPMBgYOmAJIro9hgCP3FraXhx7k3/IVHn6qOD/fgEPPAwJZJMim50AAAAASUVORK5CYII=",
	Terminal = "iVBORw0KGgoAAAANSUhEUgAAABQAAAAWCAYAAADAQbwGAAABN0lEQVR4nO2UPUoEQRCFv94dcFjQRBAMjExEwcwLeAJDA8/lFTyAGBpo6hE2EGFzRfBndmf6SWM1Nu3MzoibCBYUTP3w+s2r6naSWKWNVorGXwK8BF6BN2BuvljioV5Z/wtwEQGdDSWfTIjdD4gpkosMc8AA5lvyXVblv5yyCSAPVovAg2cxyoCCPQOHwJnpFXqagUwhaKgvayR5SdeSNiQdSJomtS6rDOfb2sT4GLgHtoEj4MbydZ+2xRLyY/M6Oax3b4ss9jaIW+AE2ALugD1gZoCBXQls9mnozZ8krUs6lfRutXNJhaRS0ljSjqTHNg1dy2J70283icPkp5EDMAH2EwnmwFr4iIBNiz7xEDdwscsUMJ+ab9nRvCcn4NLklS1x3XGPXTLleINk/Qt7XD4b/19sfmsfDRLjM5j9E4wAAAAASUVORK5CYII=",
	Players = "iVBORw0KGgoAAAANSUhEUgAAABQAAAAWCAYAAADAQbwGAAABrUlEQVR4nO2UP2tUURDFf/vWBP+ghREttFAICIIgWKhB/AKCINpY26n4JUQrLUTBxu9gp4XYiJUWKVUkFjYakYiCIZvN7k+unLfcPLYzjeCBy9w7c+6ZGea+11PZSjRbqsa/IthkfwFYBL4Dr4HTnaStXQBeASvAW+DypngZinpKXXczvqiH1UadiZ1Xv3V4G+pCdCZZbwAzwDDnAXAAuAKM4y/2KjAHrIU3BPrA9UnPUX6mjtVhMhbcU2fVveoxdb+6W31cVbaR/dO2QtLKzQQGsbdDuKMuJ9GKejf+RxV/rF6LzqTCg+rXkJbie+B0PEz8c8SW1UN1hWfUD8lWWrilzlVtjbIfpdKCfer9xAfqR/VsEdwGvAB2VE9pCTiaIXSfjfHPh9fPOgI8LzpF8DywPZdK8E0ITSVav9sesAo8AT4Bo8R+1lPurl3qYtVq237By0x/6l3Ufme15PJY1yI4jl1VTyQ+O+Uu3Qx/Rq+eU9+nqiJmbDm/q76MZlqFtVhPPan+qkRqtOcf6vHwm1qw/tu0U7wE7ATWM4Aavfj3ABfDbzYR/v+x+Vv8BqylmNrIS6n8AAAAAElFTkSuQmCC",
	Keyboard = "iVBORw0KGgoAAAANSUhEUgAAABQAAAAWCAYAAADAQbwGAAABJUlEQVR4nOWUMUoEQRBFXzs9irEgXsJbiGJgYOAJjDyCspgopmLoKQRj0/UiJuqKsJEyq1tS6y8ZGpYFZxKxoJmarurf/1d1dzIz+rSlXtH4K4CXgPU0rpKZfQB3wA2wDEx/QaoB9oGtDFTAELjuqHYd2HFAt1WgBo6BNdFPCwAi5xW4EAYB6LI/gQNgQ7IXNSxyHoEzYfwA1krY7CC5Lhn6breqRciZJzu6moARsFcyjIVPRbKzLu9m0uYxP2oHA7DS4sMOkjOtwk/kPwMPCh4B78Cb4hP9N4pl5b7I9/jMMRW0UrcayboHTotahsyh5s6BFfmOYdi3DfwZ6zgGDpTFaFcM4+pF1+edxalGbl297dnXzE7MbGzdbexY/jjw/x5Y+rQvlYDmeOuNhcQAAAAASUVORK5CYII=",
	Info = "iVBORw0KGgoAAAANSUhEUgAAABQAAAAWCAYAAADAQbwGAAABVElEQVR4nOWUQUoDQRBF/0wSszGClzAaj+IpIhrcihfxAtm4EHIKRcII6i6nkIjGRFxoZr60/MFKZWYIGNxYMBTdXfWmu6t+RySxTovXSsMfAGvyDQAnAIYAJgDmAJ4BXAE4NHHxEjHcob5Yfp/kLRdt7sZDknsuD9/1sAOSuySfDCR1oNTAxyR3XP4CsEnyQcEfBnZD8pzkJ8nMrAe7I7lRBjx2xwuAYF2tTzTOXNxRGTBRsD9msGnBXKr4xAIj09hTAC1Tr0xV7AN4BXCq+cjV9c3m2bJv+gYwMWcAHgULP0JZXuz+ZC3fyQGAbQDvSz1XkGeBI+3K72CmeXsdUByVVwjsa1f+tdiSWi41pvGR8n7MVKihvrJ9lrfIBcmBqW6+fl/Vh+FrSwFWKVmFUtpVSsk12VlBy8mqWq7J10n2JLsXAYO/ljLqRTC6xv6nLzZ+a1/iB6CZoQW3RAAAAABJRU5ErkJggg==",
	Document = "iVBORw0KGgoAAAANSUhEUgAAABQAAAAWCAYAAADAQbwGAAABUElEQVR4nM2Vv0oEQQzGf+OtCv7DXgsfwMpDECtryxMthHuS60XsfAURFh9AxFZbH8De5kBFLBQL3chARnNxb1bxED8Is5NMPpIvw2wQEUaJsZGy8QeEJSANdmRygycMTsO42QfOgRbwZpIr4ABYBY6Brimo+mQQsRax7XzWLkTkTETuRORUfcGeqdNwSqub1DXauK4zwCWwCCwDJ+r/QFFDWGmrwbQs6n8FesCG7neUYytHOKCxWaPtKVns4hpYAjoDGTUadvW7yGiZrCMilfXlKhStJOqXkCb/ouucvzp1hGlQC8AVMK/kKfYAtIEb428cSkQfWNdpp8Sg1fXd2SxhamEa2AVmXfwJONRKg0/OaTgBrKlOlWn5UWO1KIZUGMW/BzYzea3vVvhsLvQwxAue2m8kXAFu3ePgkWLtLxF3UUv5OUrL4Z+vX+P//wLeAaBxCkGSGJmYAAAAAElFTkSuQmCC",
	Servers = "iVBORw0KGgoAAAANSUhEUgAAABQAAAAWCAYAAADAQbwGAAAAoUlEQVR4nOWSsQqDMBBAX2wHwckvsL/Q0f9f3JzcOhQdu7TQgoucBIyE1ICc2TwIhMvlcdw7IyKkjCwpjdMDB0CUp3czvHrz7IBxKTA7HchS+3AJE6zNXtAW+K9DC9MupXF/faBNFErgz118YAvclMAncA+BH+CrlPKOSbkoO5xiUtaHVFJyJXDc6rABqgNS6hBoV6ZUSnnFpByOLCmNUwJnNPw2Z/l7cuUAAAAASUVORK5CYII=",
	Person = "iVBORw0KGgoAAAANSUhEUgAAABQAAAAWCAYAAADAQbwGAAABs0lEQVR4nLWVv0vbURTFP8ZY2sEscZDiVMjQUgcnF7VgoUvHgsWhKEgcClX033FRWrSlOJRCxw52cHDpohQEB+ng6o9BmphTXjwPH9/kawxND7zc9+Pck/vufTfpk0QvUeipGjeCm4D+YbyPgn2+cvjYBr4D/cBVPPc6IuzHHEXeM2DGXAiCkhqSqp53O+bs31wXk0gGobkOowH8AUrAS+ARcAR8A06Be05X3X7X0dk5omFCwWJTwCdg2PuBewK8BnYsWrdfS1FSBNKIozkGxoAh29/eHzGvBe0EwzeuOunPgZ++ZrDT3l/JRtbpHU4Au8AFMOAcBXvu/ckcP/IEz3zNiPTpDPm8o6CS+Qdg1BWuOV81r0fTh5xFWuVY+vvAOvAC+AysAb+Ax0AV2AI2zLu8TTBGHEhPgDLwAFjKcMo+P2iXskImT6Fyr4B94Cnw1s4PfdV3tvvmNVqCcssELEqqeP5F0mBOq5UkfTWvImne8+Z52ssLknYk7d2xhwPvh6Q3eb0cEj4OfASWfZV62qd+CUVX/BCYddpuOFbedNg1dYeabfBvasXfw57hv/0F9Ax/AbTXanAoAfXcAAAAAElFTkSuQmCC",
	Logo = "iVBORw0KGgoAAAANSUhEUgAAABIAAAAKCAYAAAC5Sw6hAAAA3klEQVR4nK3Sq06DQRQE4N4QPALBNqlFIgiWJgTfBEn6CCgUGoXkDRC8AJYgikNW9oKpQXBRiI8cOIXtz1V0k0l2ds/OzpndGmoFGqhjDTOc53qzUvcFJQmBVs4vfI6t/4iVZF64nwLHmOK2sl9P56WBBaHAOp5wk7yfor3krb8cXWKMBzyjkw5WMMQdVpM3M7sJRrguhTaxhy7aldt30tVR8pPkh9jF9netLfRd5HKFRxykyOlPrUV4cShQBhk8RDfwkiKDbDEcB97qf/0bFVdnuM/85pd/1L0/3RLGK/NGCVzv/A35AAAAAElFTkSuQmCC",
	Bars = "iVBORw0KGgoAAAANSUhEUgAAAAsAAAANCAYAAAB/9ZQ7AAAA80lEQVR4nGWRvU6CYQyFHwSFyCKSGAZHooHbcPY23LkTFxfvg83Ja3AgLC7GhZjwkzCAWvNgX/Pls0nz/vS0pz0lIloRQUQ8RMRz3uve0I8AXRsAl3k/z7ORHrrAXQYCWAEjYA5cFRDQAS4ED4FWJXAG9IFusp0Cd8BM8AtwCywz6SuTZHwCJsncE9zOalHr08Re+mfp+TsfdTN5nwyHAkWN5j/oL0DW46oaKvBRkdCAbFZ8BxbASak8BqbZt+3I4r9y3QD3JdFPs62k+ZblDdikQgIf1d+J7clBBLo5F3INbCvbk3FdlqG95iI0gaX/v4F/ALXVW49MN1RhAAAAAElFTkSuQmCC",
	Flake1 = "iVBORw0KGgoAAAANSUhEUgAAAAgAAAAICAYAAADED76LAAAAM0lEQVR4nGP8//8/Az7ABKV/MjAwgFTC8A+YAkaoCdiMYUQ2gaAVBBX8QhOH82FuIN8KAKS5EOfgnZTOAAAAAElFTkSuQmCC",
	Flake2 = "iVBORw0KGgoAAAANSUhEUgAAAAgAAAAICAYAAADED76LAAAAUklEQVR4nGP8//8/Az7AhEZvZ2Bg2IYiBjIBiuf/R4AFMHGY5E6oxB8oBoFdIDmY0b+wWP8b3YpZSFbMhokzQn0BMukfAwPDRqhuf5gYTAFOAADbMmL2jAmcNwAAAABJRU5ErkJggg==",
	Flake3 = "iVBORw0KGgoAAAANSUhEUgAAAAgAAAAICAYAAADED76LAAAAM0lEQVR4nGP8//8/Az7ABKW/MTAwgFQi468gCUaoCbiMYYSZQNAKyhV8xyIHFoM5EicAAMIQEdrYUHRKAAAAAElFTkSuQmCC",
	Flake4 = "iVBORw0KGgoAAAANSUhEUgAAAAgAAAAICAYAAADED76LAAAAUklEQVR4nGP8//8/Az7AhEZvZ2Bg2IYiBjIBiuf/R4AFMHGY5E6oxB8oBoFdIDmY0b+wWP8b3YpZSFbMhokzQn0BMukfAwPDRqhuf5gYTAFOAADbMmL2jAmcNwAAAABJRU5ErkJggg==",
	Flake5 = "iVBORw0KGgoAAAANSUhEUgAAAAgAAAAICAYAAADED76LAAAAMklEQVR4nGP8//8/Az7AhFcWTcFvBgYGkHEgDGKDASOSFeh2MZJsxR9sbGQrCJqAFQAAviUP8VKqirYAAAAASUVORK5CYII=",
	Arrow = "iVBORw0KGgoAAAANSUhEUgAAAAcAAAAGCAYAAAAPDoR2AAAAU0lEQVR4nH2OsQmAQBRDn3KbCCJ2lu4/gp2IiOASHvjk9LcaCCEkkFQqX6iBCSiNE7iAHH5BbdXVFzl0V/sSFjbqFsGhds+cmqIwqLM6hk/V36EbmH5UxOzPVfgAAAAASUVORK5CYII=",
}

return Icons
end function __DARKLUA_BUNDLE_MODULES.b():typeof(__modImpl())local v=__DARKLUA_BUNDLE_MODULES.cache.b if not v then v={c=__modImpl()}__DARKLUA_BUNDLE_MODULES.cache.b=v end return v.c end end do local function __modImpl()--!nonstrict
-- Elements: sections and controls. Sizes are measured from the reference screenshot.


local Core = __DARKLUA_BUNDLE_MODULES.a()
local Icons = __DARKLUA_BUNDLE_MODULES.b()

local Elements = {}


local Gap = 6
local PadTop = 6
local PadBottom = 6
local SidePad = 6
local HeaderHeight = 24
local OptionHeight = 18
local MaxOptions = 8

Elements.Keybinds = {} -- { Name, Get = function -> KeyCode }
Elements.KeybindListeners = {}

-- Shared helpers ---------------------------------------------------------------
local function Run(Callback, ...)
	if not Callback then
		return
	end
	local Args = table.pack(...)
	task.spawn(function()
		local Success, Problem = pcall(Callback, table.unpack(Args, 1, Args.n))
		if not Success then
			Core.Log("Error", Problem)
		end
	end)
end

local function Register(Options, Control)
	local Flag = Options.Flag
	if Flag then
		Core.Flags[Flag] = Control:Get()
		Core.Options[Flag] = {
			Get = function()
				return Control:Get()
			end,
			Set = function(Value, Silent)
				Control:Set(Value, Silent)
			end,
		}
	end
end

local function Publish(Options, Value)
	if Options.Flag then
		Core.Flags[Options.Flag] = Value
	end
end

local function IsPress(Input)
	return Input.UserInputType == Enum.UserInputType.MouseButton1 or Input.UserInputType == Enum.UserInputType.Touch
end

-- True when an open popup lies between the pointer and Object.
local function IsCovered(Object, Position)
	local Popup = Core.Popup
	return Popup ~= nil and not Object:IsDescendantOf(Popup.Frame) and Core.IsOver(Popup.Frame, Position)
end

-- Stops enclosing scroll frames from panning while a control is being dragged.
local function LockScrolling(Object)
	local Locked = {}
	local Current = Object.Parent
	while Current do
		if Current:IsA("ScrollingFrame") and Current.ScrollingEnabled then
			Current.ScrollingEnabled = false
			table.insert(Locked, Current)
		end
		Current = Current.Parent
	end
	return function()
		for _, Frame in Locked do
			Frame.ScrollingEnabled = true
		end
		table.clear(Locked)
	end
end

-- Drag for objects that live inside a popup: returns a function that disconnects
-- everything (Core.Drag keeps its connections until Unload).
local function PopupDrag(Handle, OnMove)
	local Active = false
	local Pressed
	local Connections = {}
	table.insert(
		Connections,
		Handle.InputBegan:Connect(function(Input)
			if IsPress(Input) then
				Active = true
				Pressed = Input
				OnMove(Input.Position, true)
			end
		end)
	)
	table.insert(
		Connections,
		Core.UserInputService.InputChanged:Connect(function(Input)
			if Active and (not Core.IsVisibleChain(Handle) or (Input.UserInputType == Enum.UserInputType.MouseMovement and Core.MouseReleased())) then
				Active = false
				return
			end
			if
				Active
				and (
					Input.UserInputType == Enum.UserInputType.MouseMovement
					or Input == Pressed
				)
			then
				OnMove(Input.Position, false)
			end
		end)
	)
	table.insert(
		Connections,
		Core.UserInputService.InputEnded:Connect(function(Input)
			if IsPress(Input) and (Input.UserInputType ~= Enum.UserInputType.Touch or Input == Pressed) then
				Active = false
			end
		end)
	)
	return function()
		Active = false
		for _, Connection in Connections do
			Connection:Disconnect()
		end
		table.clear(Connections)
	end
end

-- 2px scrollbar: black track with an Accent thumb, driven by a ScrollingFrame
-- whose window and canvas heights the caller supplies.
local function Scrollbar(Parent, Scroller, Position, Height, GetCanvas, InPopup)
	local Track = Core.Create("Frame", {
		Name = "ScrollTrack",
		Position = Position,
		Size = UDim2.fromOffset(2, Height),
		ZIndex = 6,
		Parent = Parent,
	})
	Core.Bind(Track, "BackgroundColor3", "Outline3")
	local Thumb = Core.Create("Frame", { Name = "Thumb", Size = UDim2.new(1, 0, 0, Height), ZIndex = 7, Parent = Track })
	Core.Bind(Thumb, "BackgroundColor3", "Accent")
	local Hit = Core.Button(Track, {
		Position = UDim2.fromOffset(-2, 0),
		Size = UDim2.new(1, 4, 1, 0),
		ZIndex = 8,
	})

	local ThumbHeight = Height
	local function Update()
		local Canvas = GetCanvas()
		Track.Visible = Canvas > Height
		if Canvas <= Height then
			return
		end
		ThumbHeight = math.max(8, math.floor(Height * Height / Canvas))
		local Alpha = math.clamp(Scroller.CanvasPosition.Y / (Canvas - Height), 0, 1)
		Thumb.Size = UDim2.new(1, 0, 0, ThumbHeight)
		Thumb.Position = UDim2.fromOffset(0, math.floor((Height - ThumbHeight) * Alpha + 0.5))
	end
	local function Seek(Point)
		local Canvas = GetCanvas()
		if Canvas <= Height or Height <= ThumbHeight then
			return
		end
		local Alpha = math.clamp((Point.Y - Track.AbsolutePosition.Y - ThumbHeight / 2) / (Height - ThumbHeight), 0, 1)
		Scroller.CanvasPosition = Vector2.new(0, math.floor(Alpha * (Canvas - Height) + 0.5))
		Update()
	end
	Scroller:GetPropertyChangedSignal("CanvasPosition"):Connect(Update)

	local Disconnect
	if InPopup then
		Disconnect = PopupDrag(Hit, Seek)
	else
		Core.Drag(Hit, function(Point)
			return not IsCovered(Hit, Point)
		end, Seek)
	end
	Update()
	return Update, Disconnect
end

local function HoverFill(Trigger, Fill)
	Core.Hover(Trigger, Fill, "Element", "HoveredElement")
end

-- Button -----------------------------------------------------------------------
function Elements.MakeButton(Parent, Options)
	local Outer, Fill = Core.Box(Parent, {
		Name = "Button",
		Position = Options.Position,
		Size = Options.Size or UDim2.new(1, 0, 0, 22),
		LayoutOrder = Options.LayoutOrder,
	})
	local Text = Core.Label(Fill, {
		Text = Options.Name or "Button",
		AlignX = "Center",
		Bold = Options.Bold,
		Truncate = true,
		Position = UDim2.fromOffset(2, 1),
		Size = UDim2.new(1, -4, 1, 0),
	})
	local Hit = Core.Button(Outer)
	HoverFill(Hit, Fill)
	Hit.Activated:Connect(function()
		Fill.BackgroundColor3 = Core.Theme.HoveredElement:Lerp(Core.Theme.Accent, 0.2)
		Core.Tween(Fill, { BackgroundColor3 = Core.Theme.HoveredElement })
		Run(Options.Callback)
	end)

	local Control = { Frame = Outer }
	function Control:Set(Value)
		Text.Text = tostring(Value)
	end
	function Control:Get()
		return Text.Text
	end
	return Control
end

-- Textbox ----------------------------------------------------------------------
function Elements.MakeTextbox(Parent, Options)
	local Outer, Fill = Core.Box(Parent, {
		Name = "Textbox",
		Position = Options.Position,
		Size = Options.Size or UDim2.new(1, 0, 0, 22),
		LayoutOrder = Options.LayoutOrder,
		Shade = false,
	})
	Fill.ClipsDescendants = true
	local Box = Core.Create("TextBox", {
		Name = "Input",
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(5, Core.TextOffset + 1),
		Size = UDim2.new(1, -10, 1, 0),
		FontFace = Core.GetFont(),
		TextSize = Core.TextSize,
		Text = tostring(Options.Default or ""),
		PlaceholderText = Options.Placeholder or "",
		TextXAlignment = Enum.TextXAlignment.Left,
		TextStrokeTransparency = 0.6,
		ClearTextOnFocus = false,
		ClipsDescendants = true,
		Parent = Fill,
	})
	Core.Bind(Box, "TextColor3", "Text")
	Core.Bind(Box, "PlaceholderColor3", "InactiveText")

	local Silenced = false
	Box:GetPropertyChangedSignal("Text"):Connect(function()
		if not Silenced then
			Run(Options.OnChange, Box.Text)
		end
	end)
	Box.FocusLost:Connect(function(EnterPressed)
		if not Core.Unloaded then
			Run(Options.Callback, Box.Text, EnterPressed == true)
		end
	end)

	local Control = { Frame = Outer, Box = Box }
	function Control:Set(Value, Silent)
		Silenced = true
		Box.Text = tostring(Value == nil and "" or Value)
		Silenced = false
		if not Silent then
			Run(Options.OnChange, Box.Text)
			Run(Options.Callback, Box.Text, false)
		end
	end
	function Control:Get()
		return Box.Text
	end
	return Control
end

-- Dropdown ---------------------------------------------------------------------
function Elements.MakeDropdown(Parent, Options)
	local Multi = Options.Multi == true
	local Placeholder = Options.Placeholder or "....."
	local Values = table.clone(Options.Values or {})
	local Selected = {} -- set of chosen values
	local Single = nil

	local Outer, Fill = Core.Box(Parent, {
		Name = "Dropdown",
		Position = Options.Position,
		Size = Options.Size or UDim2.new(1, 0, 0, 22),
		LayoutOrder = Options.LayoutOrder,
		Shade = 225,
	})
	local Display = Core.Label(Fill, {
		Color = Options.TextColor or "InactiveText",
		Truncate = true,
		Position = UDim2.fromOffset(5, 1),
		Size = UDim2.new(1, -24, 1, 0),
	})
	local ArrowAsset = Core.GetAsset("Arrow.png", Icons.Arrow)
	if ArrowAsset then
		local Arrow = Core.Create("ImageLabel", {
			Name = "Arrow",
			BackgroundTransparency = 1,
			Position = UDim2.new(1, -13, 0, 7),
			Size = UDim2.fromOffset(7, 6),
			Image = ArrowAsset,
			Parent = Fill,
		})
		Core.Bind(Arrow, "ImageColor3", "Text")
	else
		Core.Label(Fill, {
			Name = "Arrow",
			Text = "v",
			Position = UDim2.new(1, -13, 0, 0),
			Size = UDim2.new(0, 7, 1, 0),
		})
	end
	local Hit = Core.Button(Outer)
	HoverFill(Hit, Fill)

	-- Multi values are reported in list order; values not (yet) listed come last.
	local function Current()
		if not Multi then
			return Single
		end
		local Result, Seen = {}, {}
		for _, Value in Values do
			if Selected[Value] and not Seen[Value] then
				Seen[Value] = true
				table.insert(Result, Value)
			end
		end
		local Extra = {}
		for Value in Selected do
			if not Seen[Value] then
				table.insert(Extra, Value)
			end
		end
		table.sort(Extra, function(Left, Right)
			return tostring(Left) < tostring(Right)
		end)
		table.move(Extra, 1, #Extra, #Result + 1, Result)
		return Result
	end

	local function Show()
		local Text
		if Multi then
			local Names = {}
			for _, Value in Current() do
				table.insert(Names, tostring(Value))
			end
			Text = table.concat(Names, ", ")
		else
			Text = Single ~= nil and tostring(Single) or ""
		end
		Display.Text = Text ~= "" and Text or Placeholder
		if Options.ColorFor then
			Core.Bind(Display, "TextColor3", Options.ColorFor(Single) or Options.TextColor or "InactiveText")
		end
	end

	local function Store(Value)
		if Multi then
			table.clear(Selected)
			if type(Value) == "table" then
				for _, Item in Value do
					Selected[Item] = true
				end
			elseif Value ~= nil then
				Selected[Value] = true
			end
		else
			if type(Value) == "table" then
				Value = Value[1]
			end
			Single = Value
		end
	end

	local Rows = {}
	local function Paint()
		for Value, Text in Rows do
			local Chosen
			if Multi then
				Chosen = Selected[Value] == true
			else
				Chosen = Single == Value
			end
			local Own = Options.ColorFor and Options.ColorFor(Value)
			Core.Bind(Text, "TextColor3", Own or (Chosen and "Accent" or "InactiveText"))
		end
	end

	local Control = { Frame = Outer }

	local function Changed(Silent)
		Show()
		Paint()
		if Options.OnSet then
			Options.OnSet(Current())
		end
		if not Silent then
			Run(Options.Callback, Current())
		end
	end

	local Own = nil -- popup opened by this dropdown
	local function IsOpen()
		return Own ~= nil and Core.Popup == Own
	end

	local function Open()
		Core.Init()
		local Count = math.max(#Values, 1)
		local Visible = math.min(Count, MaxOptions)
		local Width = math.floor(Outer.AbsoluteSize.X)
		local ViewHeight = Visible * OptionHeight
		local Disconnect = nil
		local PopupFill = Core.OpenPopup(Outer, Width, ViewHeight + 2, function()
			Own = nil
			table.clear(Rows)
			if Disconnect then
				Disconnect()
			end
		end)
		Own = Core.Popup
		local Scroller = Core.Create("ScrollingFrame", {
			Name = "Options",
			BackgroundTransparency = 1,
			Size = UDim2.fromScale(1, 1),
			CanvasSize = UDim2.fromOffset(0, Count * OptionHeight),
			ScrollBarThickness = 0,
			ScrollingDirection = Enum.ScrollingDirection.Y,
			Parent = PopupFill,
		})
		local Scrolls = Count > Visible
		if #Values == 0 then
			Core.Label(Scroller, {
				Text = "No options",
				Color = "InactiveText",
				Position = UDim2.fromOffset(5, 0),
				Size = UDim2.new(1, -10, 0, OptionHeight),
			})
		end
		local Added = {}
		local Index = 0
		for _, Value in Values do
			if Added[Value] then
				continue
			end
			Added[Value] = true
			local Row = Core.Create("Frame", {
				Name = "Option",
				Position = UDim2.fromOffset(0, Index * OptionHeight),
				Size = UDim2.new(1, Scrolls and -4 or 0, 0, OptionHeight),
				Parent = Scroller,
			})
			Index += 1
			Core.Bind(Row, "BackgroundColor3", "Element")
			Rows[Value] = Core.Label(Row, {
				Text = tostring(Value),
				Truncate = true,
				Position = UDim2.fromOffset(5, 0),
				Size = UDim2.new(1, -10, 1, 0),
			})
			local RowHit = Core.Button(Row)
			Core.Hover(RowHit, Row, "Element", "HoveredElement")
			RowHit.Activated:Connect(function()
				if Multi then
					Selected[Value] = not Selected[Value] or nil
					Changed(false)
				else
					Single = Value
					Core.ClosePopup()
					Changed(false)
				end
			end)
		end
		Scroller.CanvasSize = UDim2.fromOffset(0, math.max(Index, 1) * OptionHeight)
		Paint()
		if Scrolls then
			local First = 0
			if not Multi then
				local Found = table.find(Values, Single)
				if Found then
					First = math.clamp(Found - 1, 0, Index - Visible)
				end
			end
			Scroller.CanvasPosition = Vector2.new(0, First * OptionHeight)
			local _, Stop = Scrollbar(PopupFill, Scroller, UDim2.new(1, -3, 0, 1), ViewHeight - 2, function()
				return Scroller.CanvasSize.Y.Offset - 2
			end, true)
			Disconnect = Stop
		end
	end

	Hit.Activated:Connect(function()
		if IsOpen() then
			Core.ClosePopup()
		else
			Open()
		end
	end)

	function Control:Set(Value, Silent)
		Store(Value)
		Changed(Silent)
	end
	function Control:Get()
		return Current()
	end
	function Control:SetValues(List)
		Values = table.clone(List or {})
		if Multi then
			for Value in Selected do
				if not table.find(Values, Value) then
					Selected[Value] = nil
				end
			end
		elseif Single ~= nil and not table.find(Values, Single) then
			Single = nil
		end
		if IsOpen() then
			Core.ClosePopup()
		end
		Changed(true)
	end

	Store(Options.Default)
	Show()
	return Control
end

-- Checkbox ---------------------------------------------------------------------
function Elements.MakeCheckbox(Parent, Options)
	local Pixels = Options.Size or 12
	local Size = typeof(Pixels) == "UDim2" and Pixels or UDim2.fromOffset(Pixels, Pixels)
	local Value = Options.Default == true
	local Outer, Fill = Core.Box(Parent, {
		Name = "Checkbox",
		Position = Options.Position,
		Size = Size,
		LayoutOrder = Options.LayoutOrder,
	})
	local Mark = Core.Create("Frame", {
		Name = "Mark",
		Position = UDim2.fromOffset(-1, -1),
		Size = UDim2.new(1, 2, 1, 2),
		BackgroundTransparency = Value and 0 or 1,
		ZIndex = 2,
		Parent = Fill,
	})
	Core.Bind(Mark, "BackgroundColor3", "Accent")
	Core.Shade(Mark, 180, 45)
	local Hit = Core.Button(Outer)
	HoverFill(Hit, Fill)

	local Control = { Frame = Outer }
	function Control:Set(New, Silent)
		Value = New == true
		Core.Tween(Mark, { BackgroundTransparency = Value and 0 or 1 })
		if Options.OnSet then
			Options.OnSet(Value)
		end
		if not Silent then
			Run(Options.Callback, Value)
		end
	end
	function Control:Get()
		return Value
	end
	Hit.Activated:Connect(function()
		Control:Set(not Value)
	end)
	return Control
end

-- Keybinds ---------------------------------------------------------------------
local Capturing = nil
local Binds = {}
local Dispatching = false

local function StopCapture()
	local Bind = Capturing
	Capturing = nil
	if Bind then
		Bind.Show()
	end
end

local function StartDispatcher()
	if Dispatching then
		return
	end
	Dispatching = true
	Core.Connect(Core.UserInputService.InputBegan, function(Input)
		if Input.UserInputType ~= Enum.UserInputType.Keyboard then
			return
		end
		local Typing = Core.UserInputService:GetFocusedTextBox() ~= nil
		if Capturing then
			local Bind = Capturing
			if Typing or not Core.IsShown(Bind.Frame) then
				StopCapture()
			else
				Capturing = nil
				local Key = Input.KeyCode
				if Key == Enum.KeyCode.Escape then
					Key = Enum.KeyCode.Unknown
				end
				Bind.Rebind(Key, false)
				return -- the press that binds never fires any bind
			end
		end
		if Typing then
			return
		end
		for _, Bind in Binds do
			local Key = Bind.Key()
			if Key ~= Enum.KeyCode.Unknown and Key == Input.KeyCode then
				Bind.Fire(Key)
			end
		end
	end)
	Core.OnUnload(function()
		Capturing = nil
		table.clear(Binds)
		table.clear(Elements.Keybinds)
		table.clear(Elements.KeybindListeners)
	end)
end

local function NotifyKeybinds()
	for _, Listener in Elements.KeybindListeners do
		Run(Listener)
	end
end

-- Sections ---------------------------------------------------------------------
local Section = {}
Section.__index = Section

function Elements.Section(Parent, Options)
	local Width = Options.Width
	local Height = Options.Height
	local Manual = Options.Manual == true
	local Outer, Fill = Core.Box(Parent, {
		Name = Options.Name or "Section",
		Position = Options.Position,
		Size = UDim2.fromOffset(Width, Height or (PadTop + PadBottom + HeaderHeight + 3)),
		LayoutOrder = Options.LayoutOrder,
		Color = "SectionBox",
		Shade = false,
	})
	local Header = Core.Create("Frame", { Name = "Header", Size = UDim2.new(1, 0, 0, HeaderHeight), Parent = Fill })
	Core.Bind(Header, "BackgroundColor3", "ConsoleTab")
	Core.Shade(Header, 180)
	Core.Label(Header, {
		Name = "Title",
		Text = Options.Name or "",
		Color = "TitleText",
		Bold = true,
		Truncate = true,
		Position = UDim2.fromOffset(7, 8),
		Size = UDim2.new(1, -13, 0, 14),
	})
	local Divider = Core.Create("Frame", {
		Name = "Divider",
		Position = UDim2.fromOffset(0, HeaderHeight),
		Size = UDim2.new(1, 0, 0, 1),
		Parent = Fill,
	})
	Core.Bind(Divider, "BackgroundColor3", "Outline1")

	local NewSection = setmetatable({ Frame = Outer, Order = 0, ContentWidth = Width - 2 - SidePad * 2 }, Section)

	if Manual then
		assert(Height, "A Manual section needs a Height")
		NewSection.Body = Core.Create("Frame", {
			Name = "Body",
			BackgroundTransparency = 1,
			Position = UDim2.fromOffset(0, HeaderHeight + 1),
			Size = UDim2.new(1, 0, 1, -(HeaderHeight + 1)),
			ClipsDescendants = true,
			Parent = Fill,
		})
		return NewSection
	end

	local BodyParent, BodyY = Fill, HeaderHeight + 1 + PadTop
	local Scroller, UpdateBar
	local ViewHeight
	if Height then
		ViewHeight = math.max(Height - 2 - 31, 0)
		Scroller = Core.Create("ScrollingFrame", {
			Name = "Scroll",
			BackgroundTransparency = 1,
			Position = UDim2.fromOffset(0, 30),
			Size = UDim2.new(1, 0, 0, ViewHeight),
			CanvasSize = UDim2.new(),
			ScrollBarThickness = 0,
			ScrollingDirection = Enum.ScrollingDirection.Y,
			Parent = Fill,
		})
		BodyParent, BodyY = Scroller, 1
	end
	local Body = Core.Create("Frame", {
		Name = "Body",
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(SidePad, BodyY),
		Size = UDim2.fromOffset(NewSection.ContentWidth, 0),
		Parent = BodyParent,
	})
	NewSection.Body = Body
	local Layout = Core.Create("UIListLayout", {
		Padding = UDim.new(0, Gap),
		SortOrder = Enum.SortOrder.LayoutOrder,
		Parent = Body,
	})
	if Scroller then
		UpdateBar = Scrollbar(Fill, Scroller, UDim2.fromOffset(Width - 6, 30), ViewHeight, function()
			return Scroller.CanvasSize.Y.Offset
		end, false)
	end

	local function Resize(Content)
		Body.Size = UDim2.fromOffset(NewSection.ContentWidth, Content)
		if Scroller then
			Scroller.CanvasSize = UDim2.fromOffset(0, 1 + Content + PadBottom)
			UpdateBar()
		else
			-- border, header, divider, padding, content, padding, border
			Outer.Size = UDim2.fromOffset(Width, 1 + HeaderHeight + 1 + PadTop + Content + PadBottom + 1)
		end
	end
	function NewSection.Resize()
		local Total, Count = 0, 0
		for _, Child in Body:GetChildren() do
			if Child:IsA("GuiObject") and Child.Visible then
				Total += Child.Size.Y.Offset
				Count += 1
			end
		end
		Resize(Total + math.max(Count - 1, 0) * Gap)
	end
	-- Also covers content parented into Body by callers.
	pcall(function()
		Layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
			Resize(Layout.AbsoluteContentSize.Y)
		end)
	end)
	NewSection.Resize()
	return NewSection
end

-- A full-width, transparent layout slot of the given height.
function Section:Row(Name, Height)
	self.Order += 1
	return Core.Create("Frame", {
		Name = Name,
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, Height),
		LayoutOrder = self.Order,
		Parent = self.Body,
	})
end

function Section:Finish(Control)
	if self.Resize then
		self.Resize()
	end
	return Control
end

local function Caption(Parent, Text, Y, RightSpace)
	return Core.Label(Parent, {
		Name = "Caption",
		Text = Text,
		Truncate = true,
		Position = UDim2.fromOffset(0, Y),
		Size = UDim2.new(1, -(RightSpace or 0), 0, 14),
	})
end

function Section:Label(Text)
	local Row = self:Row("Label", 12)
	local Label = Caption(Row, tostring(Text or ""), 0)
	local Control = { Frame = Row }
	function Control:Set(Value)
		Label.Text = tostring(Value)
	end
	function Control:Get()
		return Label.Text
	end
	return self:Finish(Control)
end

function Section:Toggle(Options)
	local Row = self:Row("Toggle", 12)
	local Control
	local Box = Elements.MakeCheckbox(Row, {
		Position = UDim2.fromOffset(0, 0),
		Size = 12,
		Default = Options.Default,
		Callback = Options.Callback,
		OnSet = function(Value)
			Publish(Options, Value)
		end,
	})
	Core.Label(Row, {
		Name = "Caption",
		Text = Options.Name or "",
		Truncate = true,
		Position = UDim2.fromOffset(18, 0),
		Size = UDim2.new(1, -18, 0, 14),
	})
	-- The caption toggles too.
	local Hit = Core.Button(Row, { Position = UDim2.fromOffset(14, 0), Size = UDim2.new(1, -14, 1, 0) })
	Hit.Activated:Connect(function()
		Box:Set(not Box:Get())
	end)
	Control = { Frame = Row }
	function Control:Set(Value, Silent)
		Box:Set(Value, Silent)
	end
	function Control:Get()
		return Box:Get()
	end
	Register(Options, Control)
	return self:Finish(Control)
end

function Section:Button(Options)
	self.Order += 1
	local Control = Elements.MakeButton(self.Body, {
		Name = Options.Name,
		Callback = Options.Callback,
		Size = UDim2.new(1, 0, 0, 22),
		LayoutOrder = self.Order,
	})
	return self:Finish(Control)
end

function Section:ButtonRow(List)
	local Row = self:Row("ButtonRow", 22)
	local Count = math.max(#List, 1)
	local Between = 6
	local Each = math.floor((self.ContentWidth - Between * (Count - 1)) / Count)
	local Buttons = {}
	for Index, Options in List do
		local X = (Index - 1) * (Each + Between)
		Buttons[Index] = Elements.MakeButton(Row, {
			Name = Options.Name,
			Callback = Options.Callback,
			Position = UDim2.fromOffset(X, 0),
			Size = UDim2.fromOffset(Index == Count and self.ContentWidth - X or Each, 22),
		})
	end
	local Control = { Frame = Row, Buttons = Buttons }
	-- Set takes a list of new captions.
	function Control:Set(Names)
		for Index, Name in Names do
			if Buttons[Index] then
				Buttons[Index]:Set(Name)
			end
		end
	end
	function Control:Get()
		local Names = {}
		for Index, Button in Buttons do
			Names[Index] = Button:Get()
		end
		return Names
	end
	return self:Finish(Control)
end

function Section:Slider(Options)
	local Min = Options.Min or 0
	local Max = Options.Max or 100
	local Decimals = Options.Decimals or 0
	local Suffix = Options.Suffix or ""
	local TrackWidth = self.ContentWidth
	local Value

	local Row = self:Row("Slider", 26)
	Caption(Row, Options.Name or "", 0, 70)
	local Display = Core.Label(Row, {
		Name = "Value",
		AlignX = "Right",
		Position = UDim2.new(1, -90, 0, 0),
		Size = UDim2.fromOffset(90, 14),
	})
	local Track = Core.Create("Frame", {
		Name = "Track",
		Position = UDim2.fromOffset(0, 16),
		Size = UDim2.new(1, 0, 0, 10),
		Parent = Row,
	})
	Core.Bind(Track, "BackgroundColor3", "SliderTrack")
	Core.Shade(Track, 215)
	local Bar = Core.Create("Frame", { Name = "Bar", ZIndex = 2, Parent = Track })
	Core.Bind(Bar, "BackgroundColor3", "Accent")
	Core.Shade(Bar, 185, 0)
	local Hit = Core.Button(Row, { Position = UDim2.fromOffset(-2, 12), Size = UDim2.new(1, 4, 0, 16) })

	local function Snap(Number)
		Number = tonumber(Number)
		if not Number or Number ~= Number then
			Number = Min
		end
		local Scale = 10 ^ Decimals
		return math.clamp(math.floor(Number * Scale + 0.5) / Scale, Min, Max)
	end
	local function Show()
		local Fraction = Max > Min and (Value - Min) / (Max - Min) or 0
		Core.Tween(Bar, { Size = UDim2.new(0, math.max(5, math.floor(Fraction * TrackWidth + 0.5)), 1, 0) }, 0.12)
		Display.Text = string.format("%." .. Decimals .. "f", Value) .. Suffix
	end

	local Control = { Frame = Row }
	function Control:Set(New, Silent)
		Value = Snap(New)
		Show()
		Publish(Options, Value)
		if not Silent then
			Run(Options.Callback, Value)
		end
	end
	function Control:Get()
		return Value
	end
	Value = Snap(Options.Default or Min)
	Show()
	Register(Options, Control)

	local Unlock
	Core.Drag(Hit, function(Point)
		if IsCovered(Hit, Point) then
			return false
		end
		if Unlock then
			Unlock()
		end
		Unlock = LockScrolling(Row)
		return true
	end, function(Point)
		local Length = Track.AbsoluteSize.X
		if Length <= 0 then
			return
		end
		local Fraction = math.clamp((Point.X - Track.AbsolutePosition.X) / Length, 0, 1)
		local New = Snap(Min + Fraction * (Max - Min))
		if New ~= Value then
			Control:Set(New)
		end
	end, function()
		if Unlock then
			Unlock()
			Unlock = nil
		end
	end)
	return self:Finish(Control)
end

function Section:Dropdown(Options)
	local Named = Options.Name ~= nil and Options.Name ~= ""
	local Row = self:Row("DropdownRow", Named and 38 or 22)
	if Named then
		Caption(Row, Options.Name, 0)
	end
	local Control = Elements.MakeDropdown(Row, {
		Position = UDim2.fromOffset(0, Named and 16 or 0),
		Size = UDim2.new(1, 0, 0, 22),
		Values = Options.Values,
		Default = Options.Default,
		Multi = Options.Multi,
		Placeholder = Options.Placeholder,
		Callback = Options.Callback,
		OnSet = function(Value)
			Publish(Options, Value)
		end,
	})
	Control.Box = Control.Frame
	Control.Frame = Row
	Register(Options, Control)
	return self:Finish(Control)
end

function Section:Textbox(Options)
	local Named = Options.Name ~= nil and Options.Name ~= ""
	-- The 24px box deliberately overlaps the following gap by 2px, as measured.
	local Row = self:Row("TextboxRow", Named and 38 or 22)
	if Named then
		Caption(Row, Options.Name, 0)
	end
	local Control = Elements.MakeTextbox(Row, {
		Position = UDim2.fromOffset(0, Named and 16 or 0),
		Size = UDim2.new(1, 0, 0, 22),
		Default = Options.Default,
		Placeholder = Options.Placeholder,
		Callback = Options.Callback,
		OnChange = function(Text)
			Publish(Options, Text)
		end,
	})
	Control.Frame = Row
	-- Silent sets skip OnChange, so keep the flag current here.
	local Set = Control.Set
	function Control:Set(Value, Silent)
		Set(self, Value, Silent)
		Publish(Options, self.Box.Text)
	end
	Register(Options, Control)
	return self:Finish(Control)
end

function Section:Keybind(Options)
	local Key = Options.Default or Enum.KeyCode.Unknown
	local Row = self:Row("Keybind", 12)
	local Name = Caption(Row, Options.Name or "", 0, 120)
	local Display = Core.Label(Row, {
		Name = "Key",
		AlignX = "Right",
		Truncate = true,
		Position = UDim2.new(1, -120, 0, 0),
		Size = UDim2.fromOffset(120, 14),
	})
	local Hit = Core.Button(Row)

	Display:GetPropertyChangedSignal("Text"):Connect(function()
		Name.Size = UDim2.new(1, -(Core.TextWidth(Display.Text) + 6), 0, 14)
	end)

	local Bind = { Frame = Row }
	local Control = { Frame = Row }
	function Bind.Show()
		if Capturing == Bind then
			Display.Text = "[...]"
		else
			Display.Text = "[" .. (Key == Enum.KeyCode.Unknown and "None" or Key.Name) .. "]"
		end
	end
	function Bind.Key()
		return Key
	end
	function Bind.Fire(Pressed)
		Run(Options.Callback, Pressed)
	end
	function Bind.Rebind(New, Silent)
		Key = typeof(New) == "EnumItem" and New or Enum.KeyCode.Unknown
		Bind.Show()
		Publish(Options, Key)
		NotifyKeybinds()
		if not Silent then
			Run(Options.Changed, Key)
		end
	end
	function Control:Set(New, Silent)
		if Capturing == Bind then
			Capturing = nil
		end
		Bind.Rebind(New, Silent)
	end
	function Control:Get()
		return Key
	end
	Hit.Activated:Connect(function()
		if Capturing == Bind then
			StopCapture()
		else
			StopCapture()
			Capturing = Bind
			Bind.Show()
		end
	end)

	StartDispatcher()
	table.insert(Binds, Bind)
	if not Options.Hidden then
		table.insert(Elements.Keybinds, {
			Name = Options.Name or "",
			Get = function()
				return Key
			end,
		})
	end
	Bind.Show()
	Register(Options, Control)
	NotifyKeybinds()
	return self:Finish(Control)
end

-- Colour picker ----------------------------------------------------------------
local function ToHex(Color)
	return string.format(
		"#%02X%02X%02X",
		math.floor(Color.R * 255 + 0.5),
		math.floor(Color.G * 255 + 0.5),
		math.floor(Color.B * 255 + 0.5)
	)
end

local function FromHex(Text)
	local Digits = string.match(Text, "^%s*#?(%x+)%s*$")
	if not Digits then
		return nil
	end
	if #Digits == 3 then
		Digits = string.gsub(Digits, "%x", "%0%0")
	end
	if #Digits ~= 6 then
		return nil
	end
	return Color3.fromRGB(
		tonumber(string.sub(Digits, 1, 2), 16),
		tonumber(string.sub(Digits, 3, 4), 16),
		tonumber(string.sub(Digits, 5, 6), 16)
	)
end

local function Marker(Parent, Size)
	local Outer = Core.Create("Frame", {
		Name = "Marker",
		Size = Size,
		BackgroundColor3 = Color3.new(0, 0, 0),
		ZIndex = 4,
		Parent = Parent,
	})
	Core.Create("Frame", {
		Position = UDim2.fromOffset(1, 1),
		Size = UDim2.new(1, -2, 1, -2),
		BackgroundColor3 = Color3.new(1, 1, 1),
		ZIndex = 4,
		Parent = Outer,
	})
	return Outer
end

function Section:ColorPicker(Options)
	local Color = Options.Default or Color3.new(1, 1, 1)
	local Hue, Saturation, Brightness = Color:ToHSV()

	local Row = self:Row("ColorPicker", 12)
	Caption(Row, Options.Name or "", 0, 33)
	local Swatch, SwatchFill = Core.Box(Row, {
		Name = "Swatch",
		Position = UDim2.new(1, -27, 0, 0),
		Size = UDim2.fromOffset(27, 12),
		Shade = false,
	})
	Core.Unbind(SwatchFill, "BackgroundColor3") -- shows its own colour, not the theme
	SwatchFill.BackgroundColor3 = Color
	Core.Create("UIGradient", {
		Rotation = 45,
		Color = ColorSequence.new(Color3.new(1, 1, 1), Color3.fromRGB(165, 165, 165)),
		Parent = SwatchFill,
	})
	local Hit = Core.Button(Swatch)

	local Refresh = nil -- redraws the open popup
	local Own = nil
	local Control = { Frame = Row }

	local function Apply(Silent)
		SwatchFill.BackgroundColor3 = Color
		Publish(Options, Color)
		if Refresh then
			Refresh()
		end
		if not Silent then
			Run(Options.Callback, Color)
		end
	end
	local function FromComponents()
		Color = Color3.fromHSV(Hue, Saturation, Brightness)
		Apply(false)
	end

	function Control:Set(New, Silent)
		if type(New) == "string" then
			New = FromHex(New)
		end
		if typeof(New) ~= "Color3" then
			return
		end
		Color = New
		local NewHue, NewSaturation, NewBrightness = New:ToHSV()
		-- Hue is undefined for greys; keep the old one so the cursor stays put.
		if NewSaturation > 0 and NewBrightness > 0 then
			Hue = NewHue
		end
		Saturation, Brightness = NewSaturation, NewBrightness
		Apply(Silent)
	end
	function Control:Get()
		return Color
	end

	local function Open()
		Core.Init()
		local Square, BarWidth = 150, 12
		local Disconnects = {}
		local PopupFill = Core.OpenPopup(Swatch, Square + BarWidth + 20, Square + 40, function()
			Refresh, Own = nil, nil
			for _, Disconnect in Disconnects do
				Disconnect()
			end
		end)
		Own = Core.Popup

		local Area = Core.Create("Frame", {
			Name = "SaturationValue",
			Position = UDim2.fromOffset(6, 6),
			Size = UDim2.fromOffset(Square, Square),
			BackgroundColor3 = Color3.new(1, 1, 1),
			Active = true,
			Parent = PopupFill,
		})
		local AreaGradient = Core.Create("UIGradient", { Parent = Area })
		local Shadow = Core.Create("Frame", {
			Name = "Value",
			Size = UDim2.fromScale(1, 1),
			BackgroundColor3 = Color3.new(0, 0, 0),
			ZIndex = 2,
			Parent = Area,
		})
		Core.Create("UIGradient", {
			Rotation = 90,
			Transparency = NumberSequence.new(1, 0),
			Parent = Shadow,
		})
		local Cursor = Marker(Area, UDim2.fromOffset(4, 4))
		local AreaHit = Core.Button(Area)

		local Bar = Core.Create("Frame", {
			Name = "Hue",
			Position = UDim2.fromOffset(Square + 12, 6),
			Size = UDim2.fromOffset(BarWidth, Square),
			BackgroundColor3 = Color3.new(1, 1, 1),
			Active = true,
			Parent = PopupFill,
		})
		local Stops = {}
		for Step = 0, 6 do
			table.insert(Stops, ColorSequenceKeypoint.new(Step / 6, Color3.fromHSV(Step / 6, 1, 1)))
		end
		Core.Create("UIGradient", { Rotation = 90, Color = ColorSequence.new(Stops), Parent = Bar })
		local Slide = Marker(Bar, UDim2.new(1, 2, 0, 3))
		local BarHit = Core.Button(Bar)

		local Hex = Elements.MakeTextbox(PopupFill, {
			Position = UDim2.fromOffset(6, Square + 12),
			Size = UDim2.fromOffset(Square + BarWidth + 6, 22),
			Callback = function(Text)
				if Core.Popup ~= Own or Own == nil then
					return
				end
				local Parsed = FromHex(Text)
				if Parsed and ToHex(Parsed) ~= ToHex(Color) then
					Control:Set(Parsed)
				elseif Refresh then
					Refresh()
				end
			end,
		})

		Refresh = function()
			AreaGradient.Color = ColorSequence.new(Color3.new(1, 1, 1), Color3.fromHSV(Hue, 1, 1))
			Cursor.Position = UDim2.fromOffset(
				math.floor(Saturation * (Square - 1) + 0.5) - 2,
				math.floor((1 - Brightness) * (Square - 1) + 0.5) - 2
			)
			Slide.Position = UDim2.fromOffset(-1, math.floor(Hue * (Square - 1) + 0.5) - 1)
			Hex:Set(ToHex(Color), true)
		end
		Refresh()

		table.insert(
			Disconnects,
			PopupDrag(AreaHit, function(Point)
				local Size = Area.AbsoluteSize
				if Size.X <= 0 or Size.Y <= 0 then
					return
				end
				Saturation = math.clamp((Point.X - Area.AbsolutePosition.X) / (Size.X - 1), 0, 1)
				Brightness = 1 - math.clamp((Point.Y - Area.AbsolutePosition.Y) / (Size.Y - 1), 0, 1)
				FromComponents()
			end)
		)
		table.insert(
			Disconnects,
			PopupDrag(BarHit, function(Point)
				local Size = Bar.AbsoluteSize
				if Size.Y <= 1 then
					return
				end
				Hue = math.clamp((Point.Y - Bar.AbsolutePosition.Y) / (Size.Y - 1), 0, 1)
				FromComponents()
			end)
		)
	end

	Hit.Activated:Connect(function()
		if Own and Core.Popup == Own then
			Core.ClosePopup()
		else
			Open()
		end
	end)

	Register(Options, Control)
	return self:Finish(Control)
end

return Elements
end function __DARKLUA_BUNDLE_MODULES.c():typeof(__modImpl())local v=__DARKLUA_BUNDLE_MODULES.cache.c if not v then v={c=__modImpl()}__DARKLUA_BUNDLE_MODULES.cache.c=v end return v.c end end do local function __modImpl()--!nonstrict
-- Players window: searchable player table plus per-player settings.


local Core = __DARKLUA_BUNDLE_MODULES.a()
local Elements = __DARKLUA_BUNDLE_MODULES.c()

local Players = {}

local RowHeight = 19
local Priorities = {} -- UserId -> "Friendly" | "Enemy" (Neutral is not stored)

-- Theme key for a priority, or nil for Neutral.
local function PriorityColor(Priority)
	return (Priority == "Friendly" or Priority == "Enemy") and Priority or nil
end

function Players.GetPriority(Player)
	return Player and Priorities[Player.UserId] or "Neutral"
end

local function TeamName(Player)
	local Team = Player.Team
	return Team and Team.Name or "None"
end

function Players.New(Options)
	Options = Options or {}
	local Service = Core.Players

	local Window = Core.Window({
		Name = "Players",
		Title = "Players",
		X = Options.X or 339,
		Y = Options.Y or 150,
		Width = 342,
		Height = 363,
	})

	local ListSection = Elements.Section(Window.Body, {
		Name = "Player",
		Position = UDim2.fromOffset(6, 6),
		Width = 328,
		Height = 180,
		Manual = true,
	})
	local SettingsSection = Elements.Section(Window.Body, {
		Name = "Settings",
		Position = UDim2.fromOffset(6, 192),
		Width = 328,
		Height = 133,
		Manual = true,
	})
	local ListBody = ListSection.Body
	local SettingsBody = SettingsSection.Body

	local Rows = {} -- Player -> { Frame, Name, Team, Priority, Connections }
	local Selected = nil
	local Query = ""
	local Order = 0
	local ThumbnailToken = 0

	-- Table ------------------------------------------------------------------
	local List

	local function Matches(Player)
		if Query == "" then
			return true
		end
		return string.find(string.lower(Player.Name), Query, 1, true) ~= nil
			or string.find(string.lower(Player.DisplayName or ""), Query, 1, true) ~= nil
	end

	local function RefreshList()
		local Count = 0
		for Player, Row in Rows do
			local Visible = Matches(Player)
			Row.Frame.Visible = Visible
			if Visible then
				Count += 1
			end
		end
		List.CanvasSize = UDim2.fromOffset(0, Count * RowHeight)
		local MaxScroll = math.max(Count * RowHeight - List.Size.Y.Offset, 0)
		if List.CanvasPosition.Y > MaxScroll then
			List.CanvasPosition = Vector2.new(0, MaxScroll)
		end
	end

	local Search = Elements.MakeTextbox(ListBody, {
		Position = UDim2.fromOffset(6, 6),
		Size = UDim2.fromOffset(314, 22),
		Placeholder = "Search...",
		OnChange = function(Text)
			Query = string.lower(Text)
			RefreshList()
		end,
	})
	Search.Box.Position = UDim2.fromOffset(6, Core.TextOffset + 1)

	for _, Column in { { "Player", 8 }, { "Team", 146 }, { "Priority", 230 } } do
		Core.Label(ListBody, {
			Name = "Header" .. Column[1],
			Text = Column[1],
			Color = "InactiveText",
			Position = UDim2.fromOffset(Column[2], 34),
			Size = UDim2.fromOffset(70, 14),
		})
	end
	local Divider = Core.Create("Frame", {
		Name = "Divider",
		Position = UDim2.fromOffset(6, 50),
		Size = UDim2.fromOffset(314, 1),
		Parent = ListBody,
	})
	Core.Bind(Divider, "BackgroundColor3", "Outline1")

	List = Core.Create("ScrollingFrame", {
		Name = "List",
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(0, 52),
		Size = UDim2.fromOffset(324, 95),
		CanvasSize = UDim2.new(),
		ScrollBarThickness = 2,
		ScrollingDirection = Enum.ScrollingDirection.Y,
		Parent = ListBody,
	}, {
		Core.Create("UIListLayout", { SortOrder = Enum.SortOrder.LayoutOrder }),
	})
	Core.Bind(List, "ScrollBarImageColor3", "Accent")

	-- Details ----------------------------------------------------------------
	local AvatarBox, AvatarFill = Core.Box(SettingsBody, {
		Name = "Avatar",
		Position = UDim2.fromOffset(6, 6),
		Size = UDim2.fromOffset(66, 66),
		Color = "Element",
		Shade = false,
	})
	local Avatar = Core.Create("ImageLabel", {
		Name = "Thumbnail",
		BackgroundTransparency = 1,
		Size = UDim2.fromScale(1, 1),
		Image = "",
		Parent = AvatarFill,
	})

	local InfoLabels = {}
	for Index = 1, 4 do
		InfoLabels[Index] = Core.Label(SettingsBody, {
			Name = "Info" .. Index,
			Position = UDim2.fromOffset(78, 8 + (Index - 1) * 17),
			Size = UDim2.fromOffset(242, 14),
			Truncate = true,
		})
	end
	local Dropdown

	local function RefreshInfo()
		local Player = Selected
		Core.Bind(InfoLabels[2], "TextColor3", Player and PriorityColor(Players.GetPriority(Player)) or "Text")
		local Values = {
			"Name: " .. (Player and Player.Name or "--"),
			"Priority: " .. (Player and Players.GetPriority(Player) or "--"),
			"Team: " .. (Player and TeamName(Player) or "--"),
			"UserId: " .. (Player and tostring(Player.UserId) or "--"),
		}
		for Index, Label in InfoLabels do
			Label.Text = Values[Index]
		end
	end

	local function RefreshRow(Player)
		local Row = Rows[Player]
		if not Row then
			return
		end
		local Priority = Players.GetPriority(Player)
		local IsSelected = Selected == Player
		Row.Frame.BackgroundTransparency = IsSelected and 0 or 1
		Row.Name.Text = Player.Name
		Row.Team.Text = TeamName(Player)
		Row.Priority.Text = Priority
		Core.Bind(Row.Name, "TextColor3", IsSelected and "Accent" or "Text")
		Core.Bind(Row.Priority, "TextColor3", PriorityColor(Priority) or "InactiveText")
	end

	local function RefreshThumbnail()
		ThumbnailToken += 1
		local Token = ThumbnailToken
		Avatar.Image = ""
		local Player = Selected
		if not Player then
			return
		end
		task.spawn(function()
			local Success, Image = pcall(function()
				return Service:GetUserThumbnailAsync(
					Player.UserId,
					Enum.ThumbnailType.HeadShot,
					Enum.ThumbnailSize.Size100x100
				)
			end)
			if Success and Image and Token == ThumbnailToken and not Core.Unloaded then
				Avatar.Image = Image
			end
		end)
	end

	local function Select(Player)
		if Selected == Player then
			return
		end
		local Previous = Selected
		Selected = Player
		if Previous then
			RefreshRow(Previous)
		end
		if Player then
			RefreshRow(Player)
		end
		Dropdown:Set(Players.GetPriority(Player), true)
		RefreshInfo()
		RefreshThumbnail()
	end

	Dropdown = Elements.MakeDropdown(SettingsBody, {
		Position = UDim2.fromOffset(6, 78),
		Size = UDim2.fromOffset(96, 22),
		Values = { "Neutral", "Friendly", "Enemy" },
		Default = "Neutral",
		TextColor = "Text",
		ColorFor = PriorityColor,
		Callback = function(Value)
			if not Selected then
				if Value ~= "Neutral" then
					Dropdown:Set("Neutral", true)
				end
				return
			end
			Priorities[Selected.UserId] = Value ~= "Neutral" and Value or nil
			RefreshRow(Selected)
			RefreshInfo()
		end,
	})

	Elements.MakeButton(SettingsBody, {
		Name = "Teleport",
		Position = UDim2.fromOffset(108, 78),
		Size = UDim2.fromOffset(86, 22),
		Callback = function()
			local Target = Selected and Selected.Character
			local Character = Core.LocalPlayer.Character
			if not Selected then
				Core.Log("Warning", "Teleport: no player selected")
			elseif Selected == Core.LocalPlayer then
				Core.Log("Warning", "Teleport: you selected yourself")
			elseif not (Target and Character) then
				Core.Log("Warning", "Teleport: character not available")
			else
				local Success, Problem = pcall(function()
					Character:PivotTo(Target:GetPivot() * CFrame.new(0, 0, 3))
				end)
				if not Success then
					Core.Log("Error", "Teleport failed: " .. tostring(Problem))
				end
			end
		end,
	})

	Elements.MakeButton(SettingsBody, {
		Name = "Print Priorities",
		Position = UDim2.fromOffset(200, 78),
		Size = UDim2.fromOffset(120, 22),
		Callback = function()
			for _, Player in Service:GetPlayers() do
				local Line = Player.Name .. ": " .. Players.GetPriority(Player)
				Core.Log("Output", Line)
				print(Line)
			end
		end,
	})

	-- Player tracking --------------------------------------------------------
	local function AddPlayer(Player)
		if Rows[Player] then
			return
		end
		Order += 1
		local Frame = Core.Create("Frame", {
			Name = "Row",
			Size = UDim2.new(1, -4, 0, RowHeight),
			BackgroundTransparency = 1,
			LayoutOrder = Order,
		})
		Core.Bind(Frame, "BackgroundColor3", "HoveredElement")
		local function Cell(Name, X, Width, Color)
			return Core.Label(Frame, {
				Name = Name,
				Color = Color,
				Position = UDim2.fromOffset(X, 3),
				Size = UDim2.fromOffset(Width, 14),
				Truncate = true,
			})
		end
		local Row = {
			Frame = Frame,
			Name = Cell("PlayerName", 8, 132, "Text"),
			Team = Cell("Team", 146, 78, "InactiveText"),
			Priority = Cell("Priority", 230, 86, "InactiveText"),
		}
		Core.Button(Frame).Activated:Connect(function()
			Select(Player)
		end)
		Row.Connection = Core.Connect(Player:GetPropertyChangedSignal("Team"), function()
			RefreshRow(Player)
			if Selected == Player then
				RefreshInfo()
			end
		end)
		Rows[Player] = Row
		RefreshRow(Player)
		Frame.Parent = List
		RefreshList()
	end

	local function RemovePlayer(Player)
		local Row = Rows[Player]
		if not Row then
			return
		end
		if Selected == Player then
			Core.ClosePopup()
			Select(nil)
		end
		Rows[Player] = nil
		Row.Connection:Disconnect()
		Row.Frame:Destroy()
		RefreshList()
	end

	Core.Connect(Service.PlayerAdded, AddPlayer)
	Core.Connect(Service.PlayerRemoving, RemovePlayer)
	for _, Player in Service:GetPlayers() do
		AddPlayer(Player)
	end
	RefreshInfo()

	return Window
end

return Players
end function __DARKLUA_BUNDLE_MODULES.d():typeof(__modImpl())local v=__DARKLUA_BUNDLE_MODULES.cache.d if not v then v={c=__modImpl()}__DARKLUA_BUNDLE_MODULES.cache.d=v end return v.c end end do local function __modImpl()--!nonstrict
-- Console window: Core log plus the game's LogService output, with search and kind filters.


local Core = __DARKLUA_BUNDLE_MODULES.a()
local Elements = __DARKLUA_BUNDLE_MODULES.c()

local Console = {}

local LineHeight = 21
local MaxLength = 500
local ViewHeight = 14 * LineHeight -- whole lines only, so none is cut in half
local MaxLines = 200
local DuplicateWindow = 1 -- seconds

function Console.New(Options)
	Options = Options or {}

	local Window = Core.Window({
		Name = "Console",
		Title = "Console",
		X = Options.X or 1541,
		Y = Options.Y or 150,
		Width = 423,
		Height = 380,
	})

	local Lines = {} -- oldest first: { Frame, Filter, Search }
	local Shown = { Output = true, Info = true, Warning = true }
	local Query = ""
	local Order = 0
	local Scroller

	local function MaxScroll()
		return math.max(Scroller.CanvasSize.Y.Offset - ViewHeight, 0)
	end

	local function AtBottom()
		return Scroller.CanvasPosition.Y >= MaxScroll() - 2
	end

	local function IsVisible(Line)
		return Shown[Line.Filter] and (Query == "" or string.find(Line.Search, Query, 1, true) ~= nil)
	end

	local function Layout(Stick)
		local Count = 0
		for _, Line in Lines do
			if Line.Frame.Visible then
				Count += 1
			end
		end
		Scroller.CanvasSize = UDim2.fromOffset(0, Count * LineHeight)
		if Stick or Scroller.CanvasPosition.Y > MaxScroll() then
			Scroller.CanvasPosition = Vector2.new(0, MaxScroll())
		end
	end

	local function Refilter()
		for _, Line in Lines do
			Line.Frame.Visible = IsVisible(Line)
		end
		Layout(true)
	end

	local Search = Elements.MakeTextbox(Window.Body, {
		Position = UDim2.fromOffset(6, 6),
		Size = UDim2.fromOffset(184, 22),
		Placeholder = "Search...",
		OnChange = function(Text)
			Query = string.lower(Text)
			Refilter()
		end,
	})
	-- The reference insets this box's text further than the default.
	Search.Box.Position = UDim2.fromOffset(10, Core.TextOffset + 1)
	Search.Box.Size = UDim2.new(1, -20, 1, 0)

	-- X is relative to the window body; squares line up with the reference.
	for _, Filter in { { "Output", 238 }, { "Info", 302 }, { "Warning", 353 } } do
		local Name, X = Filter[1], Filter[2]
		local Checkbox = Elements.MakeCheckbox(Window.Body, {
			Position = UDim2.fromOffset(X, 14),
			Size = 7,
			Default = true,
			Callback = function(Value)
				Shown[Name] = Value
				Refilter()
			end,
		})
		local Width = Core.TextWidth(Name) + 1
		Core.Label(Window.Body, {
			Name = Name .. "Label",
			Text = Name,
			Color = "TitleText",
			Bold = true,
			Position = UDim2.fromOffset(X + 11, 10),
			Size = UDim2.fromOffset(Width, 14),
		})
		Core.Button(Window.Body, {
			Name = Name .. "Hit",
			Position = UDim2.fromOffset(X + 9, 8),
			Size = UDim2.fromOffset(Width + 2, 18),
		}).Activated:Connect(function()
			Checkbox:Set(not Checkbox:Get())
		end)
	end

	local _, LogFill = Core.Box(Window.Body, {
		Name = "Log",
		Position = UDim2.fromOffset(6, 34),
		Size = UDim2.new(1, -12, 1, -40),
		Color = "SectionBox",
		Shade = false,
	})
	Scroller = Core.Create("ScrollingFrame", {
		Name = "Lines",
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(0, 6),
		Size = UDim2.new(1, 0, 0, ViewHeight),
		CanvasSize = UDim2.new(),
		ScrollBarThickness = 2,
		ScrollingDirection = Enum.ScrollingDirection.Y,
		Parent = LogFill,
	}, {
		Core.Create("UIListLayout", { SortOrder = Enum.SortOrder.LayoutOrder }),
	})
	Core.Bind(Scroller, "ScrollBarImageColor3", "Accent")

	local function Draw(Entry)
		local Kind = string.upper(Entry.Kind)
		local Prefix = "[" .. Entry.Time .. "] [" .. Kind .. "]"
		local Message = string.gsub(Entry.Message, "[\r\n\t]+", " ")
		if #Message > MaxLength then
			Message = string.sub(Message, 1, MaxLength) .. "..."
		end
		local Offset = Core.TextWidth(Prefix) + 7

		Order += 1
		local Frame = Core.Create("Frame", {
			Name = "Line",
			BackgroundTransparency = 1,
			Size = UDim2.new(1, 0, 0, LineHeight),
			LayoutOrder = Order,
		})
		Core.Label(Frame, {
			Name = "Prefix",
			Text = Prefix,
			Color = "TitleText",
			Bold = true,
			Position = UDim2.fromOffset(10, 6),
			Size = UDim2.fromOffset(Offset, 14),
		})
		Core.Label(Frame, {
			Name = "Message",
			Text = Message,
			Color = "InactiveText",
			Truncate = true,
			Position = UDim2.fromOffset(10 + Offset, 6),
			Size = UDim2.new(1, -(10 + Offset) - 6, 0, 14),
		})

		local Line = {
			Frame = Frame,
			Filter = Entry.Kind == "Error" and "Warning" or (Shown[Entry.Kind] ~= nil and Entry.Kind or "Output"),
			Search = string.lower(Prefix .. " " .. Message),
		}
		Frame.Visible = IsVisible(Line)
		Frame.Parent = Scroller
		table.insert(Lines, Line)
		while #Lines > MaxLines do
			table.remove(Lines, 1).Frame:Destroy()
		end
	end

	local Queue = {}
	local function Append(Entry)
		table.insert(Queue, Entry)
		if #Queue > MaxLines then
			table.remove(Queue, 1)
		end
	end
	Core.Connect(Core.RunService.RenderStepped, function()
		if #Queue == 0 or not (Window.Frame.Visible and Window.Frame.Parent.Visible) then
			return
		end
		local Stick = AtBottom()
		local Pending = Queue
		Queue = {}
		for _, Entry in Pending do
			Draw(Entry)
		end
		Layout(Stick)
	end)

	-- A message that was both Core.Log'ged and printed arrives from both sources; show it once.
	local Recent = { Core = {}, Game = {} }
	local function IsDuplicate(Source, Message)
		local Now = os.clock()
		local Other = Recent[Source == "Core" and "Game" or "Core"]
		for Index = #Other, 1, -1 do
			if Now - Other[Index].At > DuplicateWindow then
				table.remove(Other, Index)
			elseif Other[Index].Message == Message then
				table.remove(Other, Index)
				return true
			end
		end
		local Own = Recent[Source]
		table.insert(Own, { Message = Message, At = Now })
		if #Own > 50 then
			table.remove(Own, 1)
		end
		return false
	end

	for _, Entry in Core.LogHistory do
		Append(Entry)
	end
	Core.OnLog(function(Entry)
		if not Core.Unloaded and not IsDuplicate("Core", Entry.Message) then
			Append(Entry)
		end
	end)

	local Kinds = {
		MessageOutput = "Output",
		MessageInfo = "Info",
		MessageWarning = "Warning",
		MessageError = "Error",
	}
	pcall(function()
		local LogService = Core.Service("LogService")
		Core.Connect(LogService.MessageOut, function(Message, MessageType)
			if not Core.Unloaded and not IsDuplicate("Game", Message) then
				Append({
					Time = os.date("%H:%M:%S"),
					Kind = Kinds[MessageType.Name] or "Output",
					Message = Message,
				})
			end
		end)
	end)

	return Window
end

return Console
end function __DARKLUA_BUNDLE_MODULES.e():typeof(__modImpl())local v=__DARKLUA_BUNDLE_MODULES.cache.e if not v then v={c=__modImpl()}__DARKLUA_BUNDLE_MODULES.cache.e=v end return v.c end end do local function __modImpl()--!nonstrict
-- Editor window: a small Luau scratchpad with line numbers.


local Core = __DARKLUA_BUNDLE_MODULES.a()
local Elements = __DARKLUA_BUNDLE_MODULES.c()

local Editor = {}

local LineHeight -- equals the calibrated text size, set in New
local CharWidth = 7
local GutterWidth = 30
local CodeX = 34 -- code origin inside the box
local TextY = 6
local ViewWidth = 509 - CodeX
local ViewHeight -- TextY plus whole lines, set in New

local DefaultSource = "-- luau\nprint('Hello World')"

local function Execute(Source)
	if not loadstring then
		Core.Log("Error", "loadstring is not available")
		return
	end
	local Success, Chunk, Problem = pcall(loadstring, Source, "=Editor")
	if not Success or type(Chunk) ~= "function" then
		Core.Log("Error", tostring(Success and Problem or Chunk))
		return
	end
	task.spawn(function()
		local Ran, RunProblem = pcall(Chunk)
		if not Ran then
			Core.Log("Error", tostring(RunProblem))
		end
	end)
end

-- Options: X, Y, Default
function Editor.New(Options)
	Core.Init()
	LineHeight = Core.TextSize
	ViewHeight = TextY + math.floor((295 - TextY) / LineHeight) * LineHeight
	Options = Options or {}

	local Window = Core.Window({
		Name = "Editor",
		Title = "Editor",
		X = Options.X or 230,
		Y = Options.Y or 1005,
		Width = 525,
		Height = ViewHeight + 74,
	})
	local Body = Window.Body

	local Outer, Fill = Core.Box(Body, {
		Name = "Code",
		Position = UDim2.fromOffset(6, 6),
		Size = UDim2.fromOffset(511, ViewHeight + 2),
		Border = "Outline1",
		Color = "ConsoleBody",
		Shade = false,
	})
	Fill.ClipsDescendants = true

	Core.Create("Frame", {
		Name = "Gutter",
		BackgroundColor3 = Color3.new(0, 0, 0),
		BackgroundTransparency = 0.88,
		Size = UDim2.new(0, GutterWidth, 1, 0),
		Parent = Fill,
	})
	local NumberClip = Core.Create("Frame", {
		Name = "Numbers",
		BackgroundTransparency = 1,
		ClipsDescendants = true,
		Size = UDim2.new(0, GutterWidth, 1, 0),
		Parent = Fill,
	})
	local Numbers = Core.Label(NumberClip, {
		Name = "LineNumbers",
		Color = "InactiveText",
		AlignX = "Right",
		AlignY = "Top",
		Position = UDim2.fromOffset(0, TextY + Core.TextOffset),
		Size = UDim2.fromOffset(28, ViewHeight),
	})
	-- The number position is managed by scrolling, so set it after Label's own nudge.
	Numbers.Position = UDim2.fromOffset(0, TextY + Core.TextOffset)

	local Scroll = Core.Create("ScrollingFrame", {
		Name = "Scroll",
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(CodeX, 0),
		Size = UDim2.fromOffset(ViewWidth, ViewHeight),
		CanvasSize = UDim2.fromOffset(ViewWidth, ViewHeight),
		ScrollingDirection = Enum.ScrollingDirection.XY,
		ScrollBarThickness = 2,
		Parent = Fill,
	})
	Core.Bind(Scroll, "ScrollBarImageColor3", "Accent")
	local Input = Core.Create("TextBox", {
		Name = "Input",
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(0, TextY + Core.TextOffset),
		Size = UDim2.fromOffset(ViewWidth, ViewHeight - TextY),
		FontFace = Core.GetFont(),
		TextSize = Core.TextSize,
		Text = "",
		MultiLine = true,
		TextWrapped = false,
		ClearTextOnFocus = false,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextYAlignment = Enum.TextYAlignment.Top,
		TextStrokeTransparency = 0.6,
		Parent = Scroll,
	})
	Core.Bind(Input, "TextColor3", "TitleText")

	local LineCount = 0

	-- Width and line count of the source.
	local function Measure(Text)
		local Lines = string.split(Text, "\n")
		local Longest = 0
		for _, Line in Lines do
			Longest = math.max(Longest, utf8.len(Line) or #Line)
		end
		return #Lines, Longest * CharWidth
	end

	local function Resize()
		local Count, Width = Measure(Input.Text)
		if Count ~= LineCount then
			LineCount = Count
			local List = table.create(Count)
			for Index = 1, Count do
				List[Index] = tostring(Index)
			end
			Numbers.Text = table.concat(List, "\n")
			Numbers.Size = UDim2.fromOffset(28, math.max(Count * LineHeight + LineHeight, ViewHeight))
		end
		local Bounds = Input.TextBounds
		local CanvasWidth = math.max(ViewWidth, math.ceil(math.max(Width, Bounds.X)) + CharWidth + 4)
		local CanvasHeight = math.max(ViewHeight, math.ceil(math.max(Count * LineHeight, Bounds.Y)) + TextY * 2)
		Input.Size = UDim2.fromOffset(CanvasWidth, CanvasHeight - TextY)
		Scroll.CanvasSize = UDim2.fromOffset(CanvasWidth, CanvasHeight)
		local MaxX, MaxY = CanvasWidth - ViewWidth, CanvasHeight - ViewHeight
		local Position = Scroll.CanvasPosition
		if Position.X > MaxX or Position.Y > MaxY then
			Scroll.CanvasPosition = Vector2.new(math.min(Position.X, MaxX), math.min(Position.Y, MaxY))
		end
	end

	-- Scroll just far enough to keep the caret visible.
	local function FollowCaret()
		local Cursor = Input.CursorPosition
		if Cursor < 1 or not Input:IsFocused() then
			return
		end
		local Lines = string.split(string.sub(Input.Text, 1, Cursor - 1), "\n")
		local X = (utf8.len(Lines[#Lines]) or #Lines[#Lines]) * CharWidth
		local Y = TextY + (#Lines - 1) * LineHeight
		local Position = Scroll.CanvasPosition
		local ScrollX, ScrollY = Position.X, Position.Y
		if X < ScrollX then
			ScrollX = math.max(X - CharWidth * 4, 0)
		elseif X + CharWidth > ScrollX + ViewWidth then
			ScrollX = X + CharWidth * 4 - ViewWidth
		end
		if Y - TextY < ScrollY then
			ScrollY = Y - TextY
		elseif Y + LineHeight + TextY > ScrollY + ViewHeight then
			ScrollY = Y + LineHeight + TextY - ViewHeight
		end
		local Canvas = Scroll.CanvasSize
		Scroll.CanvasPosition = Vector2.new(
			math.clamp(ScrollX, 0, math.max(Canvas.X.Offset - ViewWidth, 0)),
			math.clamp(ScrollY, 0, math.max(Canvas.Y.Offset - ViewHeight, 0))
		)
	end

	Input:GetPropertyChangedSignal("Text"):Connect(function()
		-- Keep every glyph 7px wide: tabs become spaces and pasted carriage returns are dropped.
		local Text = Input.Text
		if string.find(Text, "[\t\r]") then
			local Cursor = Input.CursorPosition
			local Before = Cursor > 0 and string.sub(Text, 1, Cursor - 1) or ""
			local function Clean(Value)
				return (string.gsub(string.gsub(Value, "\r", ""), "\t", "    "))
			end
			Input.Text = Clean(Text)
			if Cursor > 0 then
				Input.CursorPosition = #Clean(Before) + 1
			end
			return
		end
		Resize()
		FollowCaret()
	end)
	Input:GetPropertyChangedSignal("TextBounds"):Connect(Resize)
	Input:GetPropertyChangedSignal("CursorPosition"):Connect(FollowCaret)
	Scroll:GetPropertyChangedSignal("CanvasPosition"):Connect(function()
		Numbers.Position = UDim2.fromOffset(0, TextY + Core.TextOffset - math.floor(Scroll.CanvasPosition.Y))
	end)

	Input.Text = Options.Default or DefaultSource
	Resize()

	Elements.MakeButton(Body, {
		Name = "Execute",
		Bold = true,
		Position = UDim2.fromOffset(6, ViewHeight + 14),
		Size = UDim2.fromOffset(77, 22),
		Callback = function()
			Execute(Input.Text)
		end,
	})
	Elements.MakeButton(Body, {
		Name = "Clear",
		Bold = true,
		Position = UDim2.fromOffset(89, ViewHeight + 14),
		Size = UDim2.fromOffset(57, 22),
		Callback = function()
			Input.Text = ""
			Scroll.CanvasPosition = Vector2.zero
		end,
	})

	function Window.GetSource()
		return Input.Text
	end
	function Window.SetSource(Text)
		Input.Text = Text
		Scroll.CanvasPosition = Vector2.zero
	end
	return Window
end

return Editor
end function __DARKLUA_BUNDLE_MODULES.f():typeof(__modImpl())local v=__DARKLUA_BUNDLE_MODULES.cache.f if not v then v={c=__modImpl()}__DARKLUA_BUNDLE_MODULES.cache.f=v end return v.c end end do local function __modImpl()--!nonstrict
-- ESP Preview window: a live 3D copy of the local player's character. Drag to rotate.
-- A plain grey dummy stands in until the character exists.


local Core = __DARKLUA_BUNDLE_MODULES.a()

local EspPreview = {}

local Limb = Color3.fromRGB(147, 144, 148)
local TorsoColor = Color3.fromRGB(91, 86, 87)
local HeadColor = Color3.fromRGB(150, 149, 152)

local ViewWidth, ViewHeight = 268, 302
local FieldOfView = 10
local Margin = 1.26 -- view height / model height, as framed in the reference
local DegreesPerPixel = 0.8
local MaxPitch = 40

local function BuildDummy()
	local Dummy = Core.Create("Model", { Name = "Dummy" })
	local function Part(Name, Size, Position, Color)
		return Core.Create("Part", {
			Name = Name,
			Anchored = true,
			Material = Enum.Material.SmoothPlastic,
			Size = Size,
			CFrame = CFrame.new(Position),
			Color = Color,
			Parent = Dummy,
		})
	end
	local Head = Part("Head", Vector3.new(2, 1, 1), Vector3.new(0, 1.52, 0), HeadColor)
	Core.Create("SpecialMesh", { MeshType = Enum.MeshType.Head, Scale = Vector3.new(1.1, 1.1, 1.1), Parent = Head })
	Part("Torso", Vector3.new(2, 2, 1), Vector3.new(0, 0, 0), TorsoColor)
	Part("Left Arm", Vector3.new(1, 2, 1), Vector3.new(-1.5, 0, 0), Limb)
	Part("Right Arm", Vector3.new(1, 2, 1), Vector3.new(1.5, 0, 0), Limb)
	Part("Left Leg", Vector3.new(0.99, 2, 1), Vector3.new(-0.5, -2, 0), Limb)
	Part("Right Leg", Vector3.new(0.99, 2, 1), Vector3.new(0.5, -2, 0), Limb)
	-- The dummy is symmetric; view it from +Z so the light falls as in the reference.
	return Dummy, Vector3.new(0, -0.507, 0), 5.1, 4, Vector3.new(0, 0, 1)
end

-- Returns a static copy of Character, or nil if it can't be copied yet.
local function CopyCharacter(Character)
	local WasArchivable = Character.Archivable
	Character.Archivable = true
	local Success, Copy = pcall(function()
		return Character:Clone()
	end)
	Character.Archivable = WasArchivable
	if not Success or not Copy then
		return nil
	end
	local Parts = 0
	for _, Object in Copy:GetDescendants() do
		if Object:IsA("LuaSourceContainer") or Object:IsA("Sound") or Object:IsA("ForceField") or Object:IsA("BillboardGui") then
			Object:Destroy()
		elseif Object:IsA("BasePart") then
			Object.Anchored = true
			Parts += 1
		elseif Object:IsA("Humanoid") then
			-- Kept so clothing renders; only its name tag and health bar are turned off.
			Object.DisplayDistanceType = Enum.HumanoidDisplayDistanceType.None
			Object.HealthDisplayType = Enum.HumanoidHealthDisplayType.AlwaysOff
		end
	end
	if Parts == 0 then
		Copy:Destroy()
		return nil
	end
	return Copy
end

-- Options: X, Y
function EspPreview.New(Options)
	Options = Options or {}

	local Window = Core.Window({
		Name = "Esp",
		Title = "ESP Preview",
		X = Options.X or 1530,
		Y = Options.Y or 663,
		Width = 284,
		Height = 348,
	})

	local _, Fill = Core.Box(Window.Body, {
		Name = "View",
		Position = UDim2.fromOffset(6, 6),
		Size = UDim2.fromOffset(ViewWidth + 2, ViewHeight + 2),
		Border = "Outline2",
		Color = "ConsoleBody",
		Shade = false,
	})

	local Viewport = Core.Create("ViewportFrame", {
		Name = "Viewport",
		BackgroundTransparency = 1,
		Size = UDim2.fromOffset(ViewWidth, ViewHeight),
		Ambient = Color3.fromRGB(204, 204, 204),
		LightColor = Color3.fromRGB(90, 90, 90),
		LightDirection = Vector3.new(-1, -1, -1),
		Parent = Fill,
	})
	local World = Core.Create("WorldModel", { Parent = Viewport })
	local Camera = Core.Create("Camera", { FieldOfView = FieldOfView, Parent = Viewport })
	Viewport.CurrentCamera = Camera

	local Model, Center, Distance, Front
	local Yaw, Pitch = 0, 0

	local function Aim()
		-- Orbit the camera around the model; 0 yaw looks at its front.
		local Angle = math.atan2(Front.X, Front.Z) + math.rad(Yaw)
		local Tilt = math.rad(Pitch)
		local Offset = Vector3.new(
			math.sin(Angle) * math.cos(Tilt) * Distance,
			math.sin(Tilt) * Distance,
			math.cos(Angle) * math.cos(Tilt) * Distance
		)
		Camera.CFrame = CFrame.lookAt(Center + Offset, Center)
	end

	local function Show(NewModel, NewCenter, Height, Width, NewFront)
		if Model then
			Model:Destroy()
		end
		Model, Center, Front = NewModel, NewCenter, NewFront
		local Span = math.max(Height, Width * ViewHeight / ViewWidth) * Margin
		Distance = Span / 2 / math.tan(math.rad(FieldOfView / 2)) + 0.5
		Model.Parent = World
		Window.Model = Model
		Aim()
	end

	local function Refresh()
		local Character = Core.LocalPlayer.Character
		local Copy = Character and CopyCharacter(Character)
		if not Copy then
			if not Model then
				Show(BuildDummy())
			end
			return
		end
		local Box, Size = Copy:GetBoundingBox()
		local Root = Copy:FindFirstChild("HumanoidRootPart")
		local Look = Root and Root.CFrame.LookVector or Vector3.new(0, 0, -1)
		Show(Copy, Box.Position, Size.Y, math.max(Size.X, Size.Z), Look)
	end

	-- Drag to rotate.
	local Handle = Core.Button(Fill, { Name = "Rotate" })
	local StartYaw, StartPitch
	Core.Drag(Handle, function()
		Window.Focus()
		StartYaw, StartPitch = Yaw, Pitch
	end, function(_, Delta)
		Yaw = (StartYaw - Delta.X * DegreesPerPixel) % 360
		Pitch = math.clamp(StartPitch + Delta.Y * DegreesPerPixel, -MaxPitch, MaxPitch)
		Aim()
	end)

	-- Re-copy once a new character has its accessories and clothing.
	local Token = 0
	local function RefreshWhenLoaded(Character)
		Token += 1
		local Mine = Token
		task.spawn(function()
			local Deadline = os.clock() + 10
			while Mine == Token and not Core.Unloaded and os.clock() < Deadline do
				local Loaded = true
				pcall(function()
					Loaded = Core.LocalPlayer:HasAppearanceLoaded()
				end)
				if Loaded and Character:FindFirstChild("HumanoidRootPart") then
					break
				end
				task.wait(0.2)
			end
			task.wait(0.5)
			if Mine == Token and not Core.Unloaded then
				Refresh()
			end
		end)
	end
	pcall(function()
		Core.Connect(Core.LocalPlayer.CharacterAdded, RefreshWhenLoaded)
		Core.Connect(Core.LocalPlayer.CharacterAppearanceLoaded, RefreshWhenLoaded)
	end)

	-- Reopening the window picks up outfit changes.
	local SetVisible = Window.SetVisible
	function Window.SetVisible(Visible)
		if Visible and not Window.Visible then
			Refresh()
		end
		SetVisible(Visible)
	end

	Refresh()
	if Core.LocalPlayer.Character then
		RefreshWhenLoaded(Core.LocalPlayer.Character)
	end

	Window.Viewport = Viewport
	Window.Camera = Camera
	Window.Refresh = Refresh
	return Window
end

return EspPreview
end function __DARKLUA_BUNDLE_MODULES.g():typeof(__modImpl())local v=__DARKLUA_BUNDLE_MODULES.cache.g if not v then v={c=__modImpl()}__DARKLUA_BUNDLE_MODULES.cache.g=v end return v.c end end do local function __modImpl()--!nonstrict
-- Servers window: public server browser with search, join and copy actions.


local Core = __DARKLUA_BUNDLE_MODULES.a()
local Elements = __DARKLUA_BUNDLE_MODULES.c()

local Servers = {}

local CardHeight = 68
local CardPitch = 74
local CardInset = 6
local ListHeight = 302 -- exactly four cards
local HighPing = 115

-- Semantic ping colours. Extra theme keys that no picker lists, so theming never changes them.
Core.Theme.PingNormal = Color3.fromRGB(200, 165, 30)
Core.Theme.PingHigh = Color3.fromRGB(200, 50, 50)

local function DefaultFetch()
	local Url = "https://games.roblox.com/v1/games/" .. tostring(game.PlaceId) .. "/servers/Public?limit=100"
	local Success, Body = pcall(function()
		return game:HttpGet(Url)
	end)
	if not Success then
		-- Some executors only expose a request function.
		local Request = request or http_request
		assert(Request, Body)
		local Result = Request({ Url = Url, Method = "GET" })
		assert(Result and Result.StatusCode == 200, "Server list request failed")
		Body = Result.Body
	end
	local Response = Core.HttpService:JSONDecode(Body)
	if type(Response) ~= "table" or type(Response.data) ~= "table" then
		error("Unexpected server list response")
	end
	local List = {}
	for _, Entry in Response.data do
		table.insert(List, {
			Id = Entry.id,
			Playing = Entry.playing,
			MaxPlayers = Entry.maxPlayers,
			Ping = Entry.ping,
		})
	end
	return List
end

local function Copy(Text, What)
	local Clipboard = setclipboard or toclipboard
	if not Clipboard then
		Core.Log("Warning", "Clipboard is not available")
		return false
	end
	local Success, Problem = pcall(Clipboard, Text)
	if Success then
		Core.Log("Info", "Copied " .. What)
	else
		Core.Log("Error", "Copy failed: " .. tostring(Problem))
	end
	return Success
end

local function JoinScript(PlaceId, JobId)
	return string.format(
		'game:GetService("TeleportService"):TeleportToPlaceInstance(%.0f, %q, game:GetService("Players").LocalPlayer)',
		PlaceId,
		JobId
	)
end

local function Teleport(JobId)
	local Success, Problem = pcall(function()
		local TeleportService = Core.Service("TeleportService")
		if JobId == "" then
			TeleportService:Teleport(game.PlaceId, Core.LocalPlayer)
		else
			TeleportService:TeleportToPlaceInstance(game.PlaceId, JobId, Core.LocalPlayer)
		end
	end)
	if not Success then
		Core.Log("Error", "Teleport failed: " .. tostring(Problem))
	end
end

local function CopyJoin(JobId)
	local Success, Text = pcall(function()
		return JoinScript(game.PlaceId, JobId)
	end)
	if Success then
		Copy(Text, "join script")
	else
		Core.Log("Error", "Copy failed: " .. tostring(Text))
	end
end

-- Options: X, Y, Fetch() -> { { Id, Playing, MaxPlayers, Ping } }
function Servers.New(Options)
	Options = Options or {}
	local Fetch = Options.Fetch or DefaultFetch

	local Window = Core.Window({
		Name = "Servers",
		Title = "Servers",
		X = Options.X or 1979,
		Y = Options.Y or 892,
		Width = 344,
		Height = 404,
	})
	local Body = Window.Body

	-- Search -----------------------------------------------------------------
	local _, SearchFill = Core.Box(Body, {
		Name = "Search",
		Position = UDim2.fromOffset(6, 6),
		Size = UDim2.fromOffset(330, 22),
		Border = "Outline2",
		Color = "Element",
	})
	local Search = Core.Create("TextBox", {
		Name = "Input",
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(10, 6 + Core.TextOffset),
		Size = UDim2.new(1, -16, 0, 14),
		FontFace = Core.GetFont(),
		TextSize = Core.TextSize,
		Text = "",
		PlaceholderText = "Search job id...",
		TextXAlignment = Enum.TextXAlignment.Left,
		TextStrokeTransparency = 0.6,
		ClearTextOnFocus = false,
		ClipsDescendants = true,
		Parent = SearchFill,
	})
	Core.Bind(Search, "TextColor3", "Text")
	Core.Bind(Search, "PlaceholderColor3", "InactiveText")

	-- List -------------------------------------------------------------------
	local _, ListFill = Core.Box(Body, {
		Name = "ListBox",
		Position = UDim2.fromOffset(6, 34),
		Size = UDim2.fromOffset(330, 304),
		Border = "Outline2",
		Color = "SectionBox",
		Shade = false,
	})
	local List = Core.Create("ScrollingFrame", {
		Name = "List",
		BackgroundTransparency = 1,
		Size = UDim2.fromOffset(328, ListHeight),
		CanvasSize = UDim2.new(),
		ScrollingDirection = Enum.ScrollingDirection.Y,
		ScrollBarThickness = 2,
		Parent = ListFill,
	})
	Core.Bind(List, "ScrollBarImageColor3", "Accent")
	local Status = Core.Label(ListFill, {
		Name = "Status",
		Color = "InactiveText",
		AlignX = "Center",
		Position = UDim2.fromOffset(8, 146),
		Size = UDim2.new(1, -16, 0, 14),
		Truncate = true,
	})

	local Data = {}
	local Cards = {} -- { Frame, Id }
	local Busy = false
	local Failure = nil

	local function Layout()
		local Query = string.lower(Search.Text)
		local Count = 0
		for _, Card in Cards do
			local Visible = Query == "" or string.find(string.lower(Card.Id), Query, 1, true) ~= nil
			Card.Frame.Visible = Visible
			if Visible then
				Card.Frame.Position = UDim2.fromOffset(0, CardInset + Count * CardPitch)
				Count += 1
			end
		end
		local Height = Count > 0 and CardInset + Count * CardPitch or 0
		List.CanvasSize = UDim2.fromOffset(0, Height)
		local MaxScroll = math.max(Height - ListHeight, 0)
		if List.CanvasPosition.Y > MaxScroll then
			List.CanvasPosition = Vector2.new(0, MaxScroll)
		end
		if Count > 0 then
			Status.Text = ""
		elseif Busy then
			Status.Text = "Loading servers..."
		elseif Failure then
			Status.Text = "Failed to load servers"
		elseif #Data == 0 then
			Status.Text = "No servers found"
		else
			Status.Text = "No matching job id"
		end
	end

	local function AddCard(Server)
		local Outer, Fill = Core.Box(List, {
			Name = "Card",
			Size = UDim2.fromOffset(324, CardHeight),
			Border = "Outline2",
			Color = "Element",
		})
		Core.Shade(Outer)
		Core.Hover(Outer, Fill, "Element", "HoveredElement")

		Core.Label(Fill, {
			Name = "Id",
			Text = Server.Id,
			Color = "TitleText",
			Bold = true,
			Truncate = true,
			Position = UDim2.fromOffset(6, 6),
			Size = UDim2.fromOffset(302, 14),
		})
		local Players = string.format("%d/%d players", Server.Playing, Server.MaxPlayers)
		Core.Label(Fill, {
			Name = "Players",
			Text = Players,
			Color = "InactiveText",
			Position = UDim2.fromOffset(6, 22),
			Size = UDim2.fromOffset(Core.TextWidth(Players), 14),
		})
		local PingColor = "InactiveText"
		if Server.Ping then
			PingColor = Server.Ping >= HighPing and "PingHigh" or "PingNormal"
		end
		Core.Label(Fill, {
			Name = "Ping",
			Text = Server.Ping and string.format("%dms", Server.Ping) or "--ms",
			Color = PingColor,
			Bold = true,
			Position = UDim2.fromOffset(6 + Core.TextWidth(Players) + 14, 22),
			Size = UDim2.fromOffset(56, 14),
		})

		local function Button(Name, X, Width, Callback)
			Elements.MakeButton(Fill, {
				Name = Name,
				Position = UDim2.fromOffset(X, 40),
				Size = UDim2.fromOffset(Width, 22),
				Bold = true,
				Callback = Callback,
			})
		end
		Button("Join", 6, 96, function()
			Teleport(Server.Id)
		end)
		Button("Script", 108, 97, function()
			CopyJoin(Server.Id)
		end)
		Button("Job", 211, 97, function()
			Copy(Server.Id, "job id")
		end)

		table.insert(Cards, { Frame = Outer, Id = Server.Id })
	end

	local function Render()
		for _, Card in Cards do
			Card.Frame:Destroy()
		end
		table.clear(Cards)
		for _, Server in Data do
			AddCard(Server)
		end
		Layout()
	end

	-- Drops malformed entries so a bad response cannot break a card.
	local function Sanitize(Result)
		local Clean = {}
		for _, Entry in Result do
			if type(Entry) == "table" and type(Entry.Id) == "string" then
				table.insert(Clean, {
					Id = Entry.Id,
					Playing = math.floor(tonumber(Entry.Playing) or 0),
					MaxPlayers = math.floor(tonumber(Entry.MaxPlayers) or 0),
					Ping = tonumber(Entry.Ping) and math.floor(tonumber(Entry.Ping)),
				})
			end
		end
		return Clean
	end

	function Window.Refresh()
		if Busy or Core.Unloaded then
			return
		end
		Busy = true
		Failure = nil
		Window.RightText.Text = "loading..."
		Layout()
		task.spawn(function()
			local Success, Result = pcall(Fetch)
			if Core.Unloaded then
				return
			end
			Busy = false
			if Success and type(Result) == "table" then
				Data = Sanitize(Result)
				Window.RightText.Text = #Data .. (#Data == 1 and " server" or " servers")
				List.CanvasPosition = Vector2.zero
				Render()
			else
				Failure = Success and "Fetch returned no list" or tostring(Result)
				Window.RightText.Text = "error"
				Core.Log("Error", "Server list: " .. Failure)
				Layout()
			end
		end)
	end

	pcall(function()
		Core.Connect(Core.Service("TeleportService").TeleportInitFailed, function(Player, _, Message)
			if Player == Core.LocalPlayer then
				Core.Log("Warning", "Join failed: " .. tostring(Message))
			end
		end)
	end)

	Search:GetPropertyChangedSignal("Text"):Connect(function()
		List.CanvasPosition = Vector2.zero
		Layout()
	end)

	local function Bottom(Name, X, Width, Callback)
		Elements.MakeButton(Body, {
			Name = Name,
			Position = UDim2.fromOffset(X, 344),
			Size = UDim2.fromOffset(Width, 22),
			Bold = true,
			Callback = Callback,
		})
	end
	Bottom("Refresh", 6, 106, function()
		Window.Refresh()
	end)
	Bottom("Rejoin", 118, 106, function()
		local Success, JobId = pcall(function()
			return game.JobId
		end)
		Teleport(Success and JobId or "")
	end)
	Bottom("Copy Join", 230, 106, function()
		local Success, JobId = pcall(function()
			return game.JobId
		end)
		CopyJoin(Success and JobId or "")
	end)

	Window.Refresh()
	return Window
end

return Servers
end function __DARKLUA_BUNDLE_MODULES.h():typeof(__modImpl())local v=__DARKLUA_BUNDLE_MODULES.cache.h if not v then v={c=__modImpl()}__DARKLUA_BUNDLE_MODULES.cache.h=v end return v.c end end do local function __modImpl()--!nonstrict
-- On-screen widgets: dock, watermark, keybind list, snow and the dim layer.


local Core = __DARKLUA_BUNDLE_MODULES.a()
local Elements = __DARKLUA_BUNDLE_MODULES.c()
local Icons = __DARKLUA_BUNDLE_MODULES.b()

local Hud = {}

local DockOrder = { "Home", "Terminal", "Players", "Keyboard", "Info", "Document", "Servers", "Person" }
local MaxText = 40

local function Truncate(Text, Limit)
	Text = tostring(Text or "")
	local Length = utf8.len(Text)
	if not Length then
		return string.sub(Text, 1, Limit)
	end
	if Length <= Limit then
		return Text
	end
	return string.sub(Text, 1, utf8.offset(Text, Limit - 2) - 1) .. "..."
end

-- The HUD panel look: four 1px rings (dark, light, dark, light) around a flat fill.
-- Returns Frame and Content; Content starts 4px inside Frame.
local function Panel(Parent, Name, FillColor)
	local Frame, Current = Core.Box(Parent, { Name = Name, Border = "Outline3", Color = "Outline2", Shade = false })
	for _, ColorKey in { "Outline3", "Outline1", FillColor or "Background" } do
		local Inner = Core.Create("Frame", {
			Name = "Ring",
			Position = UDim2.fromOffset(1, 1),
			Size = UDim2.new(1, -2, 1, -2),
			Parent = Current,
		})
		Core.Bind(Inner, "BackgroundColor3", ColorKey)
		Current = Inner
	end
	Current.Name = "Content"
	-- Root panels sit on layer 1, HUD panels on layer 2.
	Core.Surface(Frame, Current, if Parent == Core.Hud then 2 else 1)
	return Frame, Current
end

local function AccentLine(Parent, Position, Size)
	local Line = Core.Create("Frame", { Name = "AccentLine", Position = Position, Size = Size, Parent = Parent })
	Core.Bind(Line, "BackgroundColor3", "Accent")
	Core.Shade(Line, 215, 0)
	return Line
end

local function Picture(Parent, Name, Data, Position, Size, ColorKey)
	local Image = Core.Create("ImageLabel", {
		Name = Name,
		BackgroundTransparency = 1,
		Position = Position,
		Size = Size,
		Image = Core.GetAsset(Name .. ".png", Data) or "",
		Parent = Parent,
	})
	Core.Bind(Image, "ImageColor3", ColorKey)
	return Image
end

function Hud.LogoAsset()
	return Core.GetAsset("Logo.png", Icons.Logo)
end

-- Dock -----------------------------------------------------------------------
function Hud.Dock(Options)
	Core.Init()
	Options = Options or {}
	local Items = Options.Items
	if not Items then
		Items = {}
		for _, Name in DockOrder do
			table.insert(Items, { Icon = Name })
		end
	end

	local Width = #Items * 26 + 4
	local Frame, Fill = Panel(Core.Root, "Dock", "Element")
	Frame.Position = UDim2.new(0.5, -math.floor(Width / 2), 0, 4)
	Frame.Size = UDim2.fromOffset(Width, 34)
	Frame.Active = true
	Core.Shade(Fill, 235)

	local Move = { Moved = false } -- shared, so a press on any part resets it
	Core.Movable(Fill:FindFirstChild("Sink"), Frame, { State = Move })
	-- The outer cells overlap the 4px border by 2px, so cells are laid out on Frame.
	local Entries = {}
	local function IsActive(Entry)
		local Window = Entry.Item.Window and Core.Windows[Entry.Item.Window]
		if Window then
			return Window.Visible
		end
		if Entry.Item.IsActive then
			return Entry.Item.IsActive()
		end
		return Entry.State
	end
	local function Refresh(Entry)
		local Active = IsActive(Entry)
		local Transparency = if Active or Entry.Hovered then 0 else 0.6
		if Entry.Transparency ~= Transparency then
			Entry.Transparency = Transparency
			Entry.Image.ImageTransparency = Transparency
			if Entry.Fallback then
				Entry.Fallback.TextTransparency = Transparency
			end
		end
		if Entry.Lit ~= Active then
			Entry.Lit = Active
			Core.Tween(Entry.Line, { BackgroundTransparency = if Active then 0 else 1 })
		end
	end

	for Index, Item in Items do
		local Left = 2 + (Index - 1) * 26
		local Cell = Core.Create("Frame", {
			Name = Item.Icon,
			BackgroundTransparency = 1,
			Position = UDim2.fromOffset(Left, 4),
			Size = UDim2.fromOffset(26, 26),
			ZIndex = 2,
			Parent = Frame,
		})
		local Glow = Core.Create("Frame", {
			Name = "Glow",
			Position = UDim2.fromOffset(2, 1),
			Size = UDim2.fromOffset(22, 24),
			BackgroundTransparency = 1,
			Parent = Cell,
		})
		Core.Bind(Glow, "BackgroundColor3", "HoveredElement")
		local Line = Core.Create("Frame", {
			Name = "Active",
			Position = UDim2.fromOffset(6, 24),
			Size = UDim2.fromOffset(14, 1),
			BackgroundTransparency = 1,
			ZIndex = 2,
			Parent = Cell,
		})
		Core.Bind(Line, "BackgroundColor3", "Accent")
		local Data = Icons[Item.Icon] or Icons.Info
		local Image = Picture(Cell, Item.Icon, Data, UDim2.fromOffset(3, 2), UDim2.fromOffset(20, 22), "Accent")
		local Entry = { Item = Item, Image = Image, Line = Line, State = Item.Default ~= false, Hovered = false, Transparency = 0 }
		if Image.Image == "" then
			Entry.Fallback = Core.Label(Cell, { Text = string.sub(Item.Icon, 1, 1), Color = "Accent", AlignX = "Center" })
		end
		local Hit = Core.Button(Cell)
		Core.Movable(Hit, Frame, { State = Move })
		Hit.MouseEnter:Connect(function()
			Entry.Hovered = true
			Core.Tween(Glow, { BackgroundTransparency = 0 })
			Refresh(Entry)
		end)
		Hit.MouseLeave:Connect(function()
			Entry.Hovered = false
			Core.Tween(Glow, { BackgroundTransparency = 1 })
			Refresh(Entry)
		end)
		Hit.Activated:Connect(function()
			if Move.Moved then
				return
			end
			local Visible = not IsActive(Entry)
			Entry.State = Visible
			local Window = Item.Window and Core.Windows[Item.Window]
			if Window then
				Window.SetVisible(Visible)
				if Visible then
					Window.Focus()
				end
			end
			if Item.Toggle then
				task.spawn(function()
					local Success, Problem = pcall(Item.Toggle, Visible)
					if not Success then
						Core.Log("Error", Problem)
					end
				end)
			end
			Refresh(Entry)
		end)
		table.insert(Entries, Entry)
		Refresh(Entry)
	end

	-- Windows can also be opened or closed elsewhere.
	Core.Connect(Core.RunService.RenderStepped, function()
		for _, Entry in Entries do
			Refresh(Entry)
		end
	end)

	return {
		Frame = Frame,
		SetVisible = function(Visible)
			Frame.Visible = Visible
		end,
	}
end

-- Watermark ------------------------------------------------------------------
local function ReadPing()
	local Success, Value = pcall(function()
		return Core.Service("Stats").Network.ServerStatsItem["Data Ping"]:GetValue()
	end)
	if not (Success and type(Value) == "number") then
		Success, Value = pcall(function()
			return Core.LocalPlayer:GetNetworkPing() * 1000
		end)
	end
	if Success and type(Value) == "number" and Value == Value and Value >= 0 and Value < math.huge then
		return math.floor(Value + 0.5)
	end
	return 0
end

function Hud.Watermark(Options)
	Core.Init()
	Options = Options or {}
	local Name = Truncate(Options.Name or "unnamed", MaxText)
	local Game = Truncate(Options.Game or "", MaxText)
	local Status = Truncate(Options.Status or "", MaxText)
	local Selected = { Game = true, Status = true, Fps = true, Ping = true }
	local RefreshRate = 0.1
	local Fps, Ping = 60, ReadPing()

	local Frame, Fill = Panel(Core.Hud, "Watermark")
	AccentLine(Fill, UDim2.fromOffset(9, -1), UDim2.new(1, -19, 0, 2))
	Picture(Fill, "Bars", Icons.Bars, UDim2.fromOffset(9, 4), UDim2.fromOffset(11, 13), "Accent")
	local NameLabel = Core.Label(Fill, { Name = "Title", Color = "TitleText", Bold = true })
	local Info = Core.Label(Fill, { Name = "Info", Color = "Text" })

	local AnchorX, AnchorY = 104, 59
	Frame.Active = true
	Core.Movable(Fill:FindFirstChild("Sink"), Frame, {
		OnMoved = function()
			AnchorX = Frame.Position.X.Offset + math.floor(Frame.Size.X.Offset / 2)
			AnchorY = Frame.Position.Y.Offset
		end,
	})
	local function Update()
		local Parts = {}
		if Selected.Game and Game ~= "" then
			table.insert(Parts, Game)
		end
		if Selected.Status and Status ~= "" then
			table.insert(Parts, Status)
		end
		if Selected.Fps then
			table.insert(Parts, Fps .. " fps")
		end
		if Selected.Ping then
			table.insert(Parts, Ping .. " ms")
		end
		local Text = table.concat(Parts, " . ")
		local NameWidth = Core.TextWidth(Name)
		local InfoWidth = Core.TextWidth(Text)
		local Content = 18 + NameWidth + (if InfoWidth > 0 then 5 + InfoWidth else 1)
		local Width = Content + 26
		NameLabel.Text = Name
		NameLabel.Position = UDim2.fromOffset(27, 6)
		NameLabel.Size = UDim2.fromOffset(NameWidth, 14)
		Info.Text = Text
		Info.Position = UDim2.fromOffset(32 + NameWidth, 6)
		Info.Size = UDim2.fromOffset(InfoWidth, 14)
		-- Centred on its anchor: 104px right of the screen centre until dragged.
		Frame.Position = UDim2.new(0.5, AnchorX - math.floor(Width / 2), 0, AnchorY)
		Core.Clamp(Frame, Width, 30)
		if not Core.IsUnrolling(Frame) then
			Frame.Size = UDim2.fromOffset(Width, 30)
		end
	end
	Update()

	local Frames, Elapsed = 0, 0
	Core.Connect(Core.RunService.RenderStepped, function(Delta)
		Frames += 1
		Elapsed += Delta
		if Elapsed < RefreshRate or Elapsed <= 0 then
			return
		end
		Fps = math.floor(Frames / Elapsed + 0.5)
		Frames, Elapsed = 0, 0
		if Frame.Visible then
			Ping = ReadPing()
			Update()
		end
	end)

	local Watermark = { Frame = Frame }
	local Shown = true
	function Watermark.SetVisible(Visible)
		if Shown == Visible then
			return
		end
		Shown = Visible
		if Visible then
			Update()
		end
		Core.Unroll(Frame, Frame.Size.X.Offset, 30, Visible)
	end
	function Watermark.SetOptions(List)
		Selected = {}
		for _, Option in List or {} do
			Selected[Option] = true
		end
		Update()
	end
	function Watermark.SetRefreshRate(Seconds)
		RefreshRate = math.max(tonumber(Seconds) or 0.1, 0)
	end
	function Watermark.SetName(Text)
		Name = Truncate(Text, MaxText)
		Update()
	end
	function Watermark.SetStatus(Text)
		Status = Truncate(Text, MaxText)
		Update()
	end
	return Watermark
end

-- Keybind list ---------------------------------------------------------------
local function KeyText(Entry)
	local Success, Value = pcall(Entry.Get)
	if not Success or Value == nil or Value == Enum.KeyCode.Unknown then
		return "[None]"
	end
	local Name = if typeof(Value) == "EnumItem" then Value.Name else tostring(Value)
	return "[" .. Truncate(Name, 16) .. "]"
end

function Hud.KeybindList(Options)
	Core.Init()
	Options = Options or {}
	local Frame, Fill = Panel(Core.Hud, "KeybindList")
	Frame.Position = UDim2.fromOffset(Options.X or 16, Options.Y or 697)
	Frame.Active = true
	AccentLine(Fill, UDim2.fromOffset(8, 6), UDim2.new(1, -16, 0, 2))
	Core.Label(Fill, {
		Name = "Title",
		Text = "Keybind",
		Color = "TitleText",
		Bold = true,
		Position = UDim2.fromOffset(8, 11),
		Size = UDim2.fromOffset(49, 14),
	})
	Core.Label(Fill, { Name = "TitleList", Text = "List", Bold = true, Position = UDim2.fromOffset(64, 11), Size = UDim2.fromOffset(28, 14) })

	local Shown = true
	local FullHeight = 46
	local Rows = {}
	local function Update()
		local Entries = Elements.Keybinds or {}
		local Width = 196
		for Index, Entry in Entries do
			local Row = Rows[Index]
			if not Row then
				local Top = 26 + (Index - 1) * 14
				Row = {
					Name = Core.Label(Fill, { Name = "RowName", Position = UDim2.fromOffset(8, Top) }),
					Key = Core.Label(Fill, {
						Name = "RowKey",
						Color = "InactiveText",
						AlignX = "Right",
						Position = UDim2.fromOffset(8, Top),
						Size = UDim2.new(1, -16, 0, 14),
					}),
				}
				Rows[Index] = Row
			end
			local Name = Truncate(Entry.Name, 40)
			local Key = KeyText(Entry)
			Row.Name.Text = Name
			Row.Name.Size = UDim2.fromOffset(Core.TextWidth(Name), 14)
			Row.Key.Text = Key
			Width = math.max(Width, Core.TextWidth(Name) + Core.TextWidth(Key) + 38)
		end
		for Index = #Rows, #Entries + 1, -1 do
			Rows[Index].Name:Destroy()
			Rows[Index].Key:Destroy()
			Rows[Index] = nil
		end
		FullHeight = if #Entries == 0 then 46 else 40 + #Entries * 14
		if not Core.IsUnrolling(Frame) then
			Frame.Size = UDim2.fromOffset(Width, FullHeight)
			Core.Clamp(Frame, Width, FullHeight)
		end
	end
	Update()

	local Listeners = Elements.KeybindListeners
	if Listeners then
		table.insert(Listeners, Update)
		Core.OnUnload(function()
			local Index = table.find(Listeners, Update)
			if Index then
				table.remove(Listeners, Index)
			end
		end)
	end
	-- Rebinding a key does not change the set, so key names are re-read a few times a second.
	local Elapsed = 0
	Core.Connect(Core.RunService.RenderStepped, function(Delta)
		Elapsed += Delta
		if Elapsed >= 0.2 and Frame.Visible then
			Elapsed = 0
			Update()
		end
	end)

	Core.Movable(Fill:FindFirstChild("Sink"), Frame)

	return {
		Frame = Frame,
		SetVisible = function(Visible)
			if Shown ~= Visible then
				Shown = Visible
				if Visible then
					Update()
				end
				Core.Unroll(Frame, Frame.Size.X.Offset, FullHeight, Visible)
			end
		end,
	}
end

-- Snow and dim ---------------------------------------------------------------
function Hud.Snow(Options)
	Core.Init()
	Options = Options or {}
	local Holder = Core.Create("Frame", {
		Name = "Snow",
		BackgroundTransparency = 1,
		Size = UDim2.fromScale(1, 1),
		ZIndex = 2,
		Parent = Core.Backdrop,
	})
	local Assets = {}
	for Index = 1, 5 do
		Assets[Index] = Core.GetAsset("Flake" .. Index .. ".png", Icons["Flake" .. Index])
	end

	local function Range(Low, High)
		return Low + math.random() * (High - Low)
	end
	local Flakes = {}
	-- X and Y are fractions of the screen, so the field follows resolution changes.
	for Index = 1, Options.Count or 70 do
		local Variant = math.random(1, 5)
		local Transparency = Range(0.15, 0.45)
		local Object
		if Assets[Variant] then
			Object = Core.Create("ImageLabel", {
				Name = "Flake",
				BackgroundTransparency = 1,
				Image = Assets[Variant],
				ImageTransparency = Transparency,
				Size = UDim2.fromOffset(8, 8),
				Parent = Holder,
			})
			Core.Bind(Object, "ImageColor3", "TitleText")
		else
			Object = Core.Create("Frame", {
				Name = "Flake",
				BackgroundTransparency = Transparency,
				Size = UDim2.fromOffset(5, 5),
				Parent = Holder,
			})
			Core.Bind(Object, "BackgroundColor3", "TitleText")
		end
		Flakes[Index] = {
			Object = Object,
			X = math.random(),
			Y = math.random(),
			Speed = Range(14, 36),
			Drift = Range(-6, 6),
			Sway = Range(4, 14),
			Phase = Range(0, math.pi * 2),
		}
	end

	local Time = 0
	local function Step(Delta)
		local Screen = Core.Gui.AbsoluteSize
		local Width, Height = math.max(Screen.X, 1), math.max(Screen.Y, 1)
		Time += Delta
		for _, Flake in Flakes do
			Flake.Y += Flake.Speed * Delta / Height
			Flake.X = (Flake.X + Flake.Drift * Delta / Width) % 1
			if Flake.Y > 1 then
				Flake.Y = -8 / Height
				Flake.X = math.random()
			end
			local X = Flake.X * Width + math.sin(Time + Flake.Phase) * Flake.Sway
			Flake.Object.Position = UDim2.fromOffset(math.floor(X), math.floor(Flake.Y * Height))
		end
	end
	Step(0)
	Core.Connect(Core.RunService.RenderStepped, function(Delta)
		if Holder.Visible then
			Step(math.min(Delta, 0.1))
		end
	end)

	return {
		Frame = Holder,
		SetVisible = function(Visible)
			Holder.Visible = Visible
		end,
	}
end

function Hud.Dim()
	Core.Init()
	local Darkness = 0.3
	local Frame = Core.Create("Frame", {
		Name = "Dim",
		BackgroundColor3 = Color3.new(0, 0, 0),
		BackgroundTransparency = 1,
		Size = UDim2.fromScale(1, 1),
		ZIndex = 1,
		Active = false,
		Parent = Core.Backdrop,
	})
	Core.Tween(Frame, { BackgroundTransparency = Darkness })
	return {
		Frame = Frame,
		SetVisible = function(Visible)
			Core.Tween(Frame, { BackgroundTransparency = Visible and Darkness or 1 })
		end,
	}
end

return Hud
end function __DARKLUA_BUNDLE_MODULES.i():typeof(__modImpl())local v=__DARKLUA_BUNDLE_MODULES.cache.i if not v then v={c=__modImpl()}__DARKLUA_BUNDLE_MODULES.cache.i=v end return v.c end end end--!nonstrict
-- unnamed: a pixel-style Roblox UI library. Bundle with darklua (see README).


local Core = __DARKLUA_BUNDLE_MODULES.a()
local Elements = __DARKLUA_BUNDLE_MODULES.c()
local Players = __DARKLUA_BUNDLE_MODULES.d()
local Console = __DARKLUA_BUNDLE_MODULES.e()
local Editor = __DARKLUA_BUNDLE_MODULES.f()
local EspPreview = __DARKLUA_BUNDLE_MODULES.g()
local Servers = __DARKLUA_BUNDLE_MODULES.h()
local Hud = __DARKLUA_BUNDLE_MODULES.i()

local Library = {
	Core = Core,
	Elements = Elements,
	Flags = Core.Flags,
	Options = Core.Options,
	Windows = {},
}

local SideColumns = { Left = 6, Right = 241 }
local ColumnWidth = 229
local DesignSize = Vector2.new(2560, 1440)

local function Serialize(Value)
	if typeof(Value) == "Color3" then
		return { Color = Value:ToHex() }
	elseif typeof(Value) == "EnumItem" then
		return { Key = Value.Name }
	end
	return Value
end

local function Deserialize(Value)
	if type(Value) == "table" then
		if Value.None then
			return nil
		elseif Value.Color then
			return Color3.fromHex(Value.Color)
		elseif Value.Key then
			return Enum.KeyCode[Value.Key]
		end
	end
	return Value
end

local function ConfigFolder()
	return Core.Folder .. "/configs"
end

local function CleanName(Name)
	return (string.gsub(Name or "", "[^%w _%-]", ""))
end

local function FilesSupported()
	return writefile ~= nil and readfile ~= nil and isfile ~= nil
end

local function ListConfigs()
	local Names = {}
	if listfiles and isfolder then
		pcall(function()
			if not isfolder(ConfigFolder()) then
				return
			end
			for _, Path in listfiles(ConfigFolder()) do
				local Name = string.match(Path, "([^/\\]+)%.json$")
				if Name then
					table.insert(Names, Name)
				end
			end
		end)
	end
	table.sort(Names)
	return Names
end

function Library.SaveConfig(Name)
	Name = CleanName(Name)
	if Name == "" then
		Core.Log("Warning", "Enter a config name first")
		return false
	end
	if not FilesSupported() or not makefolder or not isfolder then
		Core.Log("Warning", "Saving configs needs file functions")
		return false
	end
	local Data = {}
	for Flag, Option in Core.Options do
		local Value = Option.Get()
		Data[Flag] = if Value == nil then { None = true } else Serialize(Value)
	end
	local Success, Problem = pcall(function()
		if not isfolder(Core.Folder) then
			makefolder(Core.Folder)
		end
		if not isfolder(ConfigFolder()) then
			makefolder(ConfigFolder())
		end
		writefile(ConfigFolder() .. "/" .. Name .. ".json", Core.HttpService:JSONEncode(Data))
	end)
	Core.Log(Success and "Info" or "Error", Success and ("Saved config " .. Name) or tostring(Problem))
	return Success
end

function Library.LoadConfig(Name)
	Name = CleanName(Name)
	local Path = ConfigFolder() .. "/" .. Name .. ".json"
	if Name == "" or not FilesSupported() or not isfile(Path) then
		Core.Log("Warning", "Config not found: " .. Name)
		return false
	end
	local Success, Data = pcall(function()
		return Core.HttpService:JSONDecode(readfile(Path))
	end)
	if not Success or type(Data) ~= "table" then
		Core.Log("Error", "Config is damaged: " .. Name)
		return false
	end
	for Flag, Value in Data do
		local Option = Core.Options[Flag]
		if Option then
			local Applied, Problem = pcall(function()
				Option.Set(Deserialize(Value))
			end)
			if not Applied then
				Core.Log("Warning", Flag .. ": " .. tostring(Problem))
			end
		end
	end
	Core.Log("Info", "Loaded config " .. Name)
	return true
end

function Library.DeleteConfig(Name)
	Name = CleanName(Name)
	local Path = ConfigFolder() .. "/" .. Name .. ".json"
	if Name == "" or not delfile or not isfile or not isfile(Path) then
		Core.Log("Warning", "Config not found: " .. Name)
		return false
	end
	local Success = pcall(delfile, Path)
	if Success then
		Core.Log("Info", "Deleted config " .. Name)
	end
	return Success
end

-- Main window ----------------------------------------------------------------
local Tabs = {}
local ActiveTab

local PageHeight = 455

local function SelectTab(Tab)
	if ActiveTab == Tab then
		return
	end
	local First = ActiveTab == nil
	ActiveTab = Tab
	Core.ClosePopup()
	local Line = Library.TabLine
	local Goal = { Position = Tab.Button.Position, Size = UDim2.fromOffset(Tab.Button.Size.X.Offset, 1) }
	if First then
		Line.Position, Line.Size = Goal.Position, Goal.Size
		Tab.Page.Visible = true
	else
		Core.Tween(Line, Goal)
		Tab.Page.Visible = false
		Core.Unroll(Tab.Page, 478, PageHeight, true)
	end
	for _, Other in Tabs do
		local Selected = Other == Tab
		if not Selected then
			Other.Page.Visible = false
		end
		Core.TweenTheme(Other.Fill, "BackgroundColor3", Selected and "Element" or "Background")
		Core.Bind(Other.Label, "TextColor3", Selected and "TitleText" or "InactiveText")
	end
end

local function LayoutTabs()
	local Width = 478
	local Count = #Tabs
	table.sort(Tabs, function(A, B)
		return A.Order < B.Order
	end)
	for Index, Tab in Tabs do
		local Left = math.floor((Index - 1) * Width / Count)
		local Right = math.floor(Index * Width / Count)
		Tab.Button.Position = UDim2.fromOffset(Left, 0)
		Tab.Button.Size = UDim2.fromOffset(Right - Left, 29)
	end
	if ActiveTab then
		Library.TabLine.Position = ActiveTab.Button.Position
		Library.TabLine.Size = UDim2.fromOffset(ActiveTab.Button.Size.X.Offset, 1)
	end
end

local function Column(Page, Side)
	local Scroll = Core.Create("ScrollingFrame", {
		Name = Side,
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(SideColumns[Side], 6),
		Size = UDim2.fromOffset(ColumnWidth, PageHeight - 14),
		CanvasSize = UDim2.new(),
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		ScrollingDirection = Enum.ScrollingDirection.Y,
		ScrollBarThickness = 2,
		Parent = Page,
	})
	Core.Bind(Scroll, "ScrollBarImageColor3", "Accent")
	Core.Create("UIListLayout", {
		Padding = UDim.new(0, 6),
		SortOrder = Enum.SortOrder.LayoutOrder,
		Parent = Scroll,
	})
	Scroll:GetPropertyChangedSignal("CanvasPosition"):Connect(Core.ClosePopup)
	return Scroll
end

local function AddTab(Name, Order)
	local Window = Library.Windows.Main
	local Button = Core.Create("Frame", { Name = Name .. "Tab", BackgroundTransparency = 1, Parent = Library.TabStrip })
	local _, Fill = Core.Box(Button, { Border = "Outline2", Color = "Background", Shade = 225 })
	local Label = Core.Label(Fill, { Text = Name, AlignX = "Center", Bold = true, Truncate = true, Color = "InactiveText" })
	local Hit = Core.Button(Button)
	local _, Page = Core.Box(Window.Body, {
		Name = Name .. "Page",
		Position = UDim2.fromOffset(6, 35),
		Size = UDim2.fromOffset(478, PageHeight),
		Border = "Outline2",
		Color = "Background",
		Shade = false,
	})
	local Outer = Page.Parent
	Outer.Visible = false
	local Tab = {
		Name = Name,
		Order = Order,
		Button = Button,
		Fill = Fill,
		Label = Label,
		Page = Outer,
		Columns = { Left = Column(Page, "Left"), Right = Column(Page, "Right") },
		SectionCount = 0,
	}
	Hit.Activated:Connect(function()
		SelectTab(Tab)
	end)
	table.insert(Tabs, Tab)
	LayoutTabs()
	return Tab
end

local function FindTab(Name)
	for _, Tab in Tabs do
		if Tab.Name == Name then
			return Tab
		end
	end
	return nil
end

-- Options: Name, Side ("Left"|"Right"), Tab (default "Main"), Height (fixed, scrolls).
local function RequireStarted()
	if not Library.Windows.Main or Core.Unloaded then
		error("Call Library.Start first (and don't add to it after Unload)", 3)
	end
end

function Library.AddSection(Options)
	RequireStarted()
	local Name = Options.Tab or "Main"
	local Tab = FindTab(Name) or AddTab(Name, 50 + #Tabs)
	local Parent = Tab.Columns[Options.Side or "Left"]
	local Section = Elements.Section(Parent, { Name = Options.Name, Width = ColumnWidth, Height = Options.Height })
	Tab.SectionCount += 1
	Section.Frame.LayoutOrder = Tab.SectionCount
	return Section
end

function Library.AddTab(Name)
	RequireStarted()
	return FindTab(Name) or AddTab(Name, 50 + #Tabs)
end

-- Menu -------------------------------------------------------------------------
local MenuVisible = true

local MenuToken = 0

function Library.SetMenuVisible(Visible)
	if MenuVisible == Visible then
		return
	end
	MenuVisible = Visible
	MenuToken += 1
	local Mine = MenuToken
	Core.ClosePopup()
	if Visible then
		Core.Root.Visible = true
		Core.Overlay.Visible = true
		Core.Backdrop.Visible = true
	end
	for _, Window in Library.Windows do
		if Window.Visible then
			Window.Animate(Visible)
		end
	end
	if Library.Dock then
		local Frame = Library.Dock.Frame
		Core.Unroll(Frame, Frame.Size.X.Offset, 34, Visible)
	end
	if Library.Dim then
		Library.Dim.SetVisible(Visible)
	end
	if not Visible then
		local function Hide()
			if Mine == MenuToken and not Core.Unloaded then
				Core.Root.Visible = false
				Core.Overlay.Visible = false
				Core.Backdrop.Visible = false
			end
		end
		if Core.Animation.Time > 0 then
			task.delay(Core.Animation.Time, Hide)
		else
			Hide()
		end
	end
end

function Library.Toggle()
	Library.SetMenuVisible(not MenuVisible)
end

local function Fit(Window)
	local Screen = Core.Gui.AbsoluteSize
	local Frame = Window.Frame
	local Width, Height = Frame.Size.X.Offset, Frame.Size.Y.Offset
	local X, Y = Frame.Position.X.Offset, Frame.Position.Y.Offset
	if Screen.X > 0 and Screen.X < DesignSize.X then
		X = X * math.max(Screen.X - Width, 0) / (DesignSize.X - Width)
	end
	if Screen.Y > 0 and Screen.Y < DesignSize.Y then
		Y = Y * math.max(Screen.Y - Height, 0) / (DesignSize.Y - Height)
	end
	Frame.Position = UDim2.fromOffset(math.floor(X), math.floor(Y))
end

local function BuildSettings()
	local Windows = Library.Windows
	local Watermark, KeybindList = Library.Watermark, Library.KeybindList

	-- Configuration
	local Configuration = Library.AddSection({ Name = "Configuration", Tab = "Settings", Side = "Left" })
	local ConfigName
	local ConfigList = Configuration:Dropdown({
		Name = "Configs",
		Values = ListConfigs(),
		Placeholder = ".....",
		Callback = function(Value)
			if Value and Value ~= "" and ConfigName then
				ConfigName:Set(Value, true)
			end
		end,
	})
	ConfigName = Configuration:Textbox({ Name = "Config Name:" })
	local function Refresh()
		ConfigList:SetValues(ListConfigs())
	end
	Configuration:ButtonRow({
		{
			Name = "Save",
			Callback = function()
				if Library.SaveConfig(ConfigName:Get()) then
					Refresh()
				end
			end,
		},
		{
			Name = "Load",
			Callback = function()
				Library.LoadConfig(ConfigName:Get())
			end,
		},
	})
	Configuration:ButtonRow({
		{
			Name = "Delete",
			Callback = function()
				if Library.DeleteConfig(ConfigName:Get()) then
					Refresh()
				end
			end,
		},
		{ Name = "Refresh", Callback = Refresh },
	})

	-- Script
	local Script = Library.AddSection({ Name = "Script", Tab = "Settings", Side = "Left" })
	Script:Button({
		Name = "Unload",
		Callback = function()
			Library.Unload()
		end,
	})

	-- Menu
	local Menu = Library.AddSection({ Name = "Menu", Tab = "Settings", Side = "Left" })
	Menu:Keybind({
		Name = "Menu Bind",
		Default = Enum.KeyCode.RightShift,
		Flag = "MenuBind",
		Hidden = true,
		Callback = Library.Toggle,
	})
	Menu:Dropdown({
		Name = "Easing Style",
		Values = { "Linear", "Sine", "Quad", "Cubic", "Quart", "Quint", "Exponential", "Circular", "Back", "Elastic", "Bounce" },
		Default = Core.Animation.Style,
		Flag = "EasingStyle",
		Callback = function(Value)
			if pcall(function()
				return Enum.EasingStyle[Value]
			end) then
				Core.Animation.Style = Value
			end
		end,
	})
	Menu:Dropdown({
		Name = "Easing Direction",
		Values = { "In", "Out", "InOut" },
		Default = Core.Animation.Direction,
		Flag = "EasingDirection",
		Callback = function(Value)
			if pcall(function()
				return Enum.EasingDirection[Value]
			end) then
				Core.Animation.Direction = Value
			end
		end,
	})
	Menu:Slider({
		Name = "Tweening Speed",
		Min = 0,
		Max = 1,
		Default = Core.Animation.Time,
		Decimals = 1,
		Flag = "TweeningSpeed",
		Callback = function(Value)
			Core.Animation.Time = Value
		end,
	})
	Menu:Textbox({
		Name = "Menu Name",
		Default = Library.Name,
		Flag = "MenuName",
		Callback = function(Text)
			if Text ~= "" then
				Library.Name = Text
				Windows.Main.SetTitle(Text)
				Watermark.SetName(Text)
			end
		end,
	})

	-- HUD
	local HudSection = Library.AddSection({ Name = "HUD", Tab = "Settings", Side = "Right" })
	Library.WatermarkToggle = HudSection:Toggle({
		Name = "Watermark",
		Default = true,
		Flag = "Watermark",
		Callback = Watermark.SetVisible,
	})
	HudSection:Dropdown({
		Name = "Options",
		Values = { "Game", "Status", "Fps", "Ping" },
		Default = { "Game", "Status", "Fps", "Ping" },
		Multi = true,
		Flag = "WatermarkOptions",
		Callback = Watermark.SetOptions,
	})
	HudSection:Slider({
		Name = "Refresh Rate",
		Min = 0.1,
		Max = 1,
		Default = 0.1,
		Decimals = 1,
		Suffix = "s",
		Flag = "RefreshRate",
		Callback = Watermark.SetRefreshRate,
	})
	Library.ConsoleToggle = HudSection:Toggle({
		Name = "Console",
		Default = true,
		Flag = "Console",
		Callback = Windows.Console.SetVisible,
	})
	Library.KeybindToggle = HudSection:Toggle({
		Name = "Keybind List",
		Default = true,
		Flag = "KeybindList",
		Callback = KeybindList.SetVisible,
	})

	-- Theming
	local Theming = Library.AddSection({ Name = "Theming", Tab = "Settings", Side = "Right" })
	local ThemeRows = {}
	for _, Entry in Core.ThemeOrder do
		local Key, Display = Entry[1], Entry[2]
		local Picker = Theming:ColorPicker({
			Name = Display,
			Default = Core.Theme[Key],
			Flag = "Theme" .. Key,
			Callback = function(Color)
				Core.SetThemeColor(Key, Color)
			end,
		})
		table.insert(ThemeRows, Picker.Frame)
	end

	local LeftHeight = 2 * 6
	for _, Section in { Configuration, Script, Menu } do
		LeftHeight += Section.Frame.Size.Y.Offset
	end
	-- Share any leftover height between the theme rows so both columns end on the same line.
	local Spare = LeftHeight - (HudSection.Frame.Size.Y.Offset + 6 + Theming.Frame.Size.Y.Offset)
	for Index = 1, math.max(Spare, 0) do
		local Row = ThemeRows[(Index - 1) % #ThemeRows + 1]
		Row.Size += UDim2.fromOffset(0, 1)
	end
	Theming.Resize()

	PageHeight = LeftHeight + 14
	for _, Tab in Tabs do
		Tab.Page.Size = UDim2.fromOffset(478, PageHeight)
		for _, Scroll in Tab.Columns do
			Scroll.Size = UDim2.fromOffset(ColumnWidth, PageHeight - 14)
		end
	end
	-- title bar and borders 32, margin 6, tab strip 29, bottom margin 6
	Windows.Main.Resize(PageHeight + 73)
end

local Started = false

-- Options: Name, Game (watermark text), Snow (default true), Dim (default true), Folder.
function Library.Start(Options)
	Options = Options or {}
	if Started then
		return Library
	end
	if Core.Unloaded then
		warn("unnamed: already unloaded; execute the script again to reopen it")
		return Library
	end
	-- Re-executing the script replaces the previous menu instead of stacking a second one.
	if getgenv then
		if getgenv().UnnamedUnload then
			pcall(getgenv().UnnamedUnload)
		end
		getgenv().UnnamedUnload = Core.Unload
	end
	Started = true
	Library.Name = Options.Name or "unnamed"
	local Folder = Options.Folder or CleanName(Library.Name)
	Core.Folder = if string.match(Folder, "%S") then Folder else "unnamed"
	Core.Init()
	if Core.Unloaded then
		return Library
	end

	local Windows = Library.Windows
	Windows.Main = Core.Window({
		Name = "Main",
		Title = Library.Name,
		TitleIcon = Hud.LogoAsset(),
		X = 822,
		Y = 517,
		Width = 492,
		Height = 523,
	})
	Library.TabStrip = Core.Create("Frame", {
		Name = "Tabs",
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(6, 6),
		Size = UDim2.fromOffset(478, 29),
		Parent = Windows.Main.Body,
	})
	Library.TabLine = Core.Create("Frame", { Name = "TabLine", ZIndex = 10, Parent = Library.TabStrip })
	Core.Bind(Library.TabLine, "BackgroundColor3", "Accent")
	local Main = AddTab("Main", 1)
	local Settings = AddTab("Settings", 100)

	Windows.Players = Players.New({})
	Windows.Console = Console.New({})
	Windows.Editor = Editor.New({})
	Windows.Esp = EspPreview.New({})
	Windows.Servers = Servers.New({ Fetch = Options.FetchServers })

	Library.Watermark = Hud.Watermark({ Name = Library.Name, Game = Options.Game })
	local Screen = Core.Gui.AbsoluteSize
	Library.KeybindList = Hud.KeybindList({ Y = Screen.Y > 0 and math.min(697, Screen.Y - 80) or nil })
	BuildSettings()

	local Items = {}
	local function WindowItem(Icon, Window)
		table.insert(Items, { Icon = Icon, Window = Window.Name })
	end
	local function ToggleItem(Icon, ToggleName)
		table.insert(Items, {
			Icon = Icon,
			IsActive = function()
				return Library[ToggleName]:Get()
			end,
			Toggle = function()
				local Control = Library[ToggleName]
				Control:Set(not Control:Get())
			end,
		})
	end
	WindowItem("Home", Windows.Main)
	WindowItem("Terminal", Windows.Editor)
	WindowItem("Players", Windows.Players)
	ToggleItem("Keyboard", "KeybindToggle")
	ToggleItem("Info", "WatermarkToggle")
	ToggleItem("Document", "ConsoleToggle")
	WindowItem("Servers", Windows.Servers)
	WindowItem("Person", Windows.Esp)
	Library.Dock = Hud.Dock({ Items = Items })

	local Snow = Options.Snow ~= false and Hud.Snow({ Count = 45 }) or nil
	Library.Snow = Snow
	if Options.Dim ~= false then
		Library.Dim = Hud.Dim()
	end

	-- Frees the mouse in first-person games while the menu is open.
	Core.Create("TextButton", {
		Name = "Modal",
		Modal = true,
		BackgroundTransparency = 1,
		Text = "",
		Size = UDim2.fromOffset(1, 1),
		Position = UDim2.fromOffset(-10, -10),
		Parent = Core.Root,
	})

	for _, Window in Windows do
		Fit(Window)
	end
	-- Small screens can't show every window at once: open the menu, leave the rest to the dock.
	if Screen.X > 0 and (Screen.X < 1800 or Screen.Y < 950) then
		-- Hide at once: nothing has been shown yet, so there is nothing to animate.
		local Time = Core.Animation.Time
		Core.Animation.Time = 0
		for _, Window in { Windows.Players, Windows.Editor, Windows.Esp, Windows.Servers } do
			Window.SetVisible(false)
		end
		Library.ConsoleToggle:Set(false)
		Core.Animation.Time = Time
	end
	Windows.Main.Focus()
	Core.Connect(Core.Gui:GetPropertyChangedSignal("AbsoluteSize"), function()
		for _, Window in Windows do
			Core.Clamp(Window.Frame, Window.Width, Window.Height)
		end
		for _, Panel in { Library.Dock, Library.KeybindList } do
			Core.Clamp(Panel.Frame, Panel.Frame.Size.X.Offset, Panel.Frame.Size.Y.Offset)
		end
	end)
	for _, Window in Windows do
		if Window.Visible then
			Window.Frame.Visible = false
			Window.Animate(true)
		end
	end
	SelectTab(FindTab(Options.Tab or "Main") or Main)
	Core.Log("Output", Library.Name .. " core loaded")
	return Library
end

-- "Neutral", "Friendly" or "Enemy", as set in the Players window.
function Library.GetPriority(Player)
	return Players.GetPriority(Player)
end

function Library.Log(Kind, Message)
	Core.Log(Kind, Message)
end

function Library.OnUnload(Callback)
	Core.OnUnload(Callback)
end

function Library.Unload()
	Core.Unload()
	table.clear(Tabs)
	ActiveTab = nil
	Started = false
end

getgenv().Library = Library
return Library
