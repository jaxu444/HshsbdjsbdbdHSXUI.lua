# HshsbdjsbdbdHSXUI.lua
Only for hsx developers

local Players=game:GetService("Players")
local TweenService=game:GetService("TweenService")
local RunService=game:GetService("RunService")

local Player=Players.LocalPlayer

pcall(function()
	Player.PlayerGui:FindFirstChild("HOLLY_AWAKENING"):Destroy()
end)

local Gui=Instance.new("ScreenGui")
Gui.Name="HOLLY_AWAKENING"
Gui.IgnoreGuiInset=true
Gui.ResetOnSpawn=false
Gui.DisplayOrder=99999
Gui.Parent=Player.PlayerGui

local BG=Instance.new("Frame")
BG.Parent=Gui
BG.Size=UDim2.fromScale(1,1)
BG.BackgroundColor3=Color3.new(0,0,0)
BG.BackgroundTransparency=.15
BG.BorderSizePixel=0

local Aura=Instance.new("ImageLabel")
Aura.Parent=BG
Aura.AnchorPoint=Vector2.new(.5,.5)
Aura.Position=UDim2.fromScale(.5,.5)
Aura.Size=UDim2.fromOffset(30,30)
Aura.BackgroundTransparency=1
Aura.Image="rbxassetid://5028857084"
Aura.ImageColor3=Color3.fromRGB(255,70,190)
Aura.ImageTransparency=.2

TweenService:Create(
	Aura,
	TweenInfo.new(.8,Enum.EasingStyle.Quart),
	{
		Size=UDim2.fromOffset(420,420),
		ImageTransparency=.55
	}
):Play()

local Sparks={}

for i=1,18 do
	local P=Instance.new("Frame")
	P.Parent=BG
	P.Size=UDim2.fromOffset(5,5)
	P.AnchorPoint=Vector2.new(.5,.5)
	P.Position=UDim2.fromScale(.5,.5)
	P.BackgroundColor3=Color3.fromRGB(255,120,220)
	P.BorderSizePixel=0

	Instance.new("UICorner",P).CornerRadius=UDim.new(1,0)

	table.insert(Sparks,P)

	local ang=math.rad((360/18)*i)
	local dist=math.random(80,140)

	TweenService:Create(
		P,
		TweenInfo.new(.7,Enum.EasingStyle.Quart),
		{
			Position=UDim2.fromScale(
				.5+math.cos(ang)*dist/900,
				.5+math.sin(ang)*dist/500
			),
			BackgroundTransparency=1
		}
	):Play()
end

task.wait(.9)
-- Energy collapses back
TweenService:Create(
	Aura,
	TweenInfo.new(.35,Enum.EasingStyle.Back,Enum.EasingDirection.In),
	{
		Size=UDim2.fromOffset(140,140),
		ImageTransparency=.1
	}
):Play()

task.wait(.28)

local Holder=Instance.new("Frame")
Holder.Parent=BG
Holder.AnchorPoint=Vector2.new(.5,.5)
Holder.Position=UDim2.fromScale(.5,.5)
Holder.Size=UDim2.fromOffset(950,120)
Holder.BackgroundTransparency=1

local Layout=Instance.new("UIListLayout")
Layout.Parent=Holder
Layout.FillDirection=Enum.FillDirection.Horizontal
Layout.HorizontalAlignment=Enum.HorizontalAlignment.Center
Layout.VerticalAlignment=Enum.VerticalAlignment.Center
Layout.Padding=UDim.new(0,4)

local Letters={}
local Text="HOLLY SCRIPT X"

for i=1,#Text do
	local c=Text:sub(i,i)

	local L=Instance.new("TextLabel")
	L.Parent=Holder
	L.Size=UDim2.fromOffset(c==" " and 18 or 42,78)
	L.Position=UDim2.new(0,0,0,-170)
	L.BackgroundTransparency=1
	L.Font=Enum.Font.GothamBlack
	L.Text=c
	L.TextScaled=true
	L.TextColor3=Color3.fromRGB(255,70,190)
	L.TextTransparency=1
	L.Rotation=math.random(-10,10)

	local S=Instance.new("UIStroke")
	S.Parent=L
	S.Color=Color3.fromRGB(255,185,235)
	S.Thickness=2
	S.Transparency=1

	table.insert(Letters,L)
end

task.wait(.15)

for _,L in ipairs(Letters) do

	TweenService:Create(
		L,
		TweenInfo.new(.45,Enum.EasingStyle.Bounce),
		{
			Position=UDim2.new(0,0,0,0),
			TextTransparency=0,
			Rotation=0
		}
	):Play()

	TweenService:Create(
		L.UIStroke,
		TweenInfo.new(.18),
		{
			Transparency=.08
		}
	):Play()

	TweenService:Create(
		Aura,
		TweenInfo.new(.15),
		{
			Size=UDim2.fromOffset(500,500),
			ImageTransparency=.45
		}
	):Play()

	task.wait(.055)
end

task.wait(.4)
-- Aura charging before the slash

TweenService:Create(
	Aura,
	TweenInfo.new(.35,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),
	{
		Size=UDim2.fromOffset(720,720),
		ImageTransparency=.08
	}
):Play()

for _,L in ipairs(Letters) do
	TweenService:Create(
		L.UIStroke,
		TweenInfo.new(.25),
		{
			Thickness=4,
			Transparency=0
		}
	):Play()
end

task.wait(.18)

local Ring=Instance.new("Frame")
Ring.Parent=BG
Ring.AnchorPoint=Vector2.new(.5,.5)
Ring.Position=UDim2.fromScale(.5,.5)
Ring.Size=UDim2.fromOffset(30,30)
Ring.BackgroundTransparency=1
Ring.ZIndex=20

local Stroke=Instance.new("UIStroke")
Stroke.Parent=Ring
Stroke.ApplyStrokeMode=Enum.ApplyStrokeMode.Border
Stroke.Color=Color3.fromRGB(255,120,220)
Stroke.Thickness=4
Stroke.Transparency=.1

local Corner=Instance.new("UICorner")
Corner.Parent=Ring
Corner.CornerRadius=UDim.new(1,0)

TweenService:Create(
	Ring,
	TweenInfo.new(.4,Enum.EasingStyle.Quart),
	{
		Size=UDim2.fromOffset(950,950)
	}
):Play()

TweenService:Create(
	Stroke,
	TweenInfo.new(.4),
	{
		Transparency=1,
		Thickness=10
	}
):Play()

task.wait(.25)

TweenService:Create(
	Aura,
	TweenInfo.new(.15),
	{
		ImageTransparency=0,
		Size=UDim2.fromOffset(950,950)
	}
):Play()

task.wait(.15)
-- CINEMATIC "\" SLASH

local Slash=Instance.new("Frame")
Slash.Parent=BG
Slash.AnchorPoint=Vector2.new(.5,.5)
Slash.Position=UDim2.fromScale(-.18,.18)
Slash.Size=UDim2.fromOffset(1250,12)
Slash.Rotation=45
Slash.BackgroundColor3=Color3.fromRGB(255,70,190)
Slash.BorderSizePixel=0
Slash.ZIndex=300

Instance.new("UICorner",Slash).CornerRadius=UDim.new(1,0)

local Core=Instance.new("Frame")
Core.Parent=Slash
Core.AnchorPoint=Vector2.new(.5,.5)
Core.Position=UDim2.fromScale(.5,.5)
Core.Size=UDim2.new(1,0,.28,0)
Core.BackgroundColor3=Color3.new(1,1,1)
Core.BorderSizePixel=0
Instance.new("UICorner",Core).CornerRadius=UDim.new(1,0)

local Trail=Instance.new("UIStroke")
Trail.Parent=Slash
Trail.Color=Color3.fromRGB(255,185,235)
Trail.Thickness=8

TweenService:Create(
	Slash,
	TweenInfo.new(.08,Enum.EasingStyle.Linear),
	{
		Position=UDim2.fromScale(1.18,.82)
	}
):Play()

local Flash=Instance.new("Frame")
Flash.Parent=BG
Flash.Size=UDim2.fromScale(1,1)
Flash.BackgroundColor3=Color3.fromRGB(255,235,248)
Flash.BackgroundTransparency=.8
Flash.BorderSizePixel=0
Flash.ZIndex=290

TweenService:Create(
	Flash,
	TweenInfo.new(.12),
	{
		BackgroundTransparency=1
	}
):Play()

task.wait(.09)

TweenService:Create(
	Slash,
	TweenInfo.new(.2),
	{
		BackgroundTransparency=1
	}
):Play()

TweenService:Create(
	Trail,
	TweenInfo.new(.2),
	{
		Transparency=1
	}
):Play()

task.wait(.15)
-- PREPARE THE WHOLE LOGO TO SPLIT

local Top=Holder:Clone()
Top.Parent=BG
Top.ZIndex=400
Top.ClipsDescendants=true
Top.Position=Holder.Position
Top.Size=Holder.Size

local Bottom=Holder:Clone()
Bottom.Parent=BG
Bottom.ZIndex=401
Bottom.ClipsDescendants=true
Bottom.Position=Holder.Position
Bottom.Size=Holder.Size

Holder.Visible=false

-- Only upper half
Top.Size=UDim2.new(
	Holder.Size.X.Scale,
	Holder.Size.X.Offset,
	0,
	Holder.AbsoluteSize.Y/2
)

-- Only lower half
Bottom.AnchorPoint=Vector2.new(.5,0)
Bottom.Position=Holder.Position+UDim2.fromOffset(0,Holder.AbsoluteSize.Y/2)

Bottom.Size=UDim2.new(
	Holder.Size.X.Scale,
	Holder.Size.X.Offset,
	0,
	Holder.AbsoluteSize.Y/2
)

task.wait(.04)

TweenService:Create(
	Top,
	TweenInfo.new(.22,Enum.EasingStyle.Quart),
	{
		Position=Top.Position-UDim2.fromOffset(0,18)
	}
):Play()

TweenService:Create(
	Bottom,
	TweenInfo.new(.22,Enum.EasingStyle.Quart),
	{
		Position=Bottom.Position+UDim2.fromOffset(0,18)
	}
):Play()

TweenService:Create(
	Aura,
	TweenInfo.new(.2),
	{
		ImageTransparency=1
	}
):Play()

task.wait(.22)

-- Separate both halves a little more

TweenService:Create(
	Top,
	TweenInfo.new(
		.35,
		Enum.EasingStyle.Quart,
		Enum.EasingDirection.Out
	),
	{
		Position=Top.Position-UDim2.fromOffset(0,38)
	}
):Play()

TweenService:Create(
	Bottom,
	TweenInfo.new(
		.35,
		Enum.EasingStyle.Quart,
		Enum.EasingDirection.Out
	),
	{
		Position=Bottom.Position+UDim2.fromOffset(0,38)
	}
):Play()

-- Pink energy stays where the slash happened

local Cut=Instance.new("Frame")
Cut.Parent=BG
Cut.AnchorPoint=Vector2.new(.5,.5)
Cut.Position=UDim2.fromScale(.5,.5)
Cut.Size=UDim2.fromOffset(1000,4)
Cut.Rotation=45
Cut.BackgroundColor3=Color3.fromRGB(255,90,210)
Cut.BorderSizePixel=0
Cut.ZIndex=450

Instance.new("UICorner",Cut).CornerRadius=UDim.new(1,0)

local CutGlow=Instance.new("UIStroke")
CutGlow.Parent=Cut
CutGlow.Color=Color3.fromRGB(255,220,245)
CutGlow.Thickness=8

TweenService:Create(
	Cut,
	TweenInfo.new(.45),
	{
		BackgroundTransparency=1
	}
):Play()

TweenService:Create(
	CutGlow,
	TweenInfo.new(.45),
	{
		Transparency=1,
		Thickness=16
	}
):Play()

task.wait(.45)
-- Fade the split logo away

for _,Obj in ipairs(Top:GetDescendants()) do
	if Obj:IsA("TextLabel") then
		TweenService:Create(
			Obj,
			TweenInfo.new(.3),
			{
				TextTransparency=1
			}
		):Play()
	end
	if Obj:IsA("UIStroke") then
		TweenService:Create(
			Obj,
			TweenInfo.new(.3),
			{
				Transparency=1
			}
		):Play()
	end
end

for _,Obj in ipairs(Bottom:GetDescendants()) do
	if Obj:IsA("TextLabel") then
		TweenService:Create(
			Obj,
			TweenInfo.new(.3),
			{
				TextTransparency=1
			}
		):Play()
	end
	if Obj:IsA("UIStroke") then
		TweenService:Create(
			Obj,
			TweenInfo.new(.3),
			{
				Transparency=1
			}
		):Play()
	end
end

task.wait(.15)

-- Main gui

local Window = Instance.new("Frame")
Window.Name = "HSX_Main"
Window.Parent=Gui
Window.AnchorPoint=Vector2.new(.5,.5)
Window.Position=UDim2.fromScale(.5,.5)
Window.Size=UDim2.fromOffset(0,0)
Window.BackgroundColor3=Color3.fromRGB(18,18,24)
Window.BackgroundTransparency=.08
Window.BorderSizePixel=0
Window.ClipsDescendants=true
Window.ZIndex=500

Instance.new("UICorner",Window).CornerRadius=UDim.new(0,20)
local Stroke=Instance.new("UIStroke")
Stroke.Parent=Window
Stroke.Color=Color3.fromRGB(255,70,190)
Stroke.Thickness=2

TweenService:Create(
	Window,
	TweenInfo.new(
		.45,
		Enum.EasingStyle.Back,
		Enum.EasingDirection.Out
	),
	{
		Size=UDim2.fromScale(.62,.72)
	}
):Play()

task.wait(.45)
local Title=Instance.new("TextLabel")
Title.Parent=Window
Title.BackgroundTransparency=1
Title.Size=UDim2.new(1,0,0,55)
Title.Font=Enum.Font.GothamBlack
Title.Text="HOLLY SCRIPT X"
Title.TextScaled=true
Title.TextColor3=Color3.fromRGB(255,70,190)
Title.TextTransparency=1
Title.ZIndex= 501

TweenService:Create(
	Title,
	TweenInfo.new(.25),
	{
		TextTransparency=0
	}
):Play()

TweenService:Create(
	BG,
	TweenInfo.new(.35),
	{
		BackgroundTransparency=1
	}
):Play()
---------------------------------------------------
-- Sidebar
---------------------------------------------------

local Sidebar=Instance.new("Frame")
Sidebar.Name="Sidebar"
Sidebar.Parent=Window
Sidebar.BackgroundColor3=Color3.fromRGB(25,25,30)
Sidebar.BorderSizePixel=0
Sidebar.Size=UDim2.new(0,165,1,0)

Instance.new("UICorner",Sidebar).CornerRadius=UDim.new(0,18)

local SidebarStroke=Instance.new("UIStroke")
SidebarStroke.Parent=Sidebar
SidebarStroke.Color=Color3.fromRGB(255,70,190)
SidebarStroke.Thickness=1.5

---------------------------------------------------
-- Pages
---------------------------------------------------

local Pages=Instance.new("Frame")
Pages.Name="Pages"
Pages.Parent=Window
Pages.BackgroundTransparency=1
Pages.BorderSizePixel=0
Pages.Position=UDim2.new(0,175,0,10)
Pages.Size=UDim2.new(1,-185,1,-20)
Pages.ClipsDescendants=true

task.wait(.6)

if Top then Top:Destroy() end
if Bottom then Bottom:Destroy() end
if Holder then Holder:Destroy() end
if Aura then Aura:Destroy() end

print("HOLLY SCRIPT X Awakening Complete")

local script= HSX_TOGGLE
local Players=game:GetService("Players")
local TweenService=game:GetService("TweenService")

local Player=Players.LocalPlayer
local Gui=Player.PlayerGui

local MainGui=nil
local Window=nil

repeat
	task.wait()
	for _,v in ipairs(Gui:GetDescendants()) do
		if v.Name=="HSX_Main" then
			Window=v
			MainGui=v.Parent
			break
		end
	end
until Window

local ToggleGui=Instance.new("ScreenGui")
ToggleGui.Name="HSX_Toggle"
ToggleGui.IgnoreGuiInset=true
ToggleGui.ResetOnSpawn=false
ToggleGui.DisplayOrder=999999
ToggleGui.Parent=Gui

local Button=Instance.new("ImageButton")
Button.Parent=ToggleGui
Button.AnchorPoint=Vector2.new(0,0)
Button.Size=UDim2.fromOffset(62,62)

-- Mobile position
Button.Position=UDim2.new(0,18,1,-165)

Button.AutoButtonColor=false
Button.BackgroundColor3=Color3.fromRGB(20,20,25)
Button.Image="rbxassetid://93450617742020"

Instance.new("UICorner",Button).CornerRadius=UDim.new(0,22)

local Stroke=Instance.new("UIStroke")
Stroke.Parent=Button
Stroke.Color=Color3.fromRGB(255,70,190)
Stroke.Thickness=2

local Hidden=false

Button.MouseButton1Click:Connect(function()

	Hidden=not Hidden

	if Hidden then

		TweenService:Create(
			Window,
			TweenInfo.new(.25,Enum.EasingStyle.Quart),
			{
				Size=UDim2.fromScale(0,0),
				BackgroundTransparency=1
			}
		):Play()

		task.wait(.25)

		Window.Visible=false

	else

		Window.Visible=true

		Window.Size=UDim2.fromScale(.01,.01)
		Window.BackgroundTransparency=1

		TweenService:Create(
			Window,
			TweenInfo.new(.3,Enum.EasingStyle.Back),
			{
				Size=UDim2.fromScale(.62,.72),
				BackgroundTransparency=.08
			}
		):Play()

	end

end)

---------------------------------------------------
-- Library
---------------------------------------------------

local Library = {}

Library.Tabs = {}
Library.CurrentTab = nil
function Library:CreateTab(Name)

	local Button = Instance.new("TextButton")
	Button.Parent = Sidebar
	Button.Size = UDim2.new(1,-12,0,42)
	Button.Position = UDim2.new(0,6,0,0)

	Button.BackgroundColor3 = Color3.fromRGB(30,30,36)
	Button.BorderSizePixel = 0
	Button.Text = Name
	Button.Font = Enum.Font.GothamBold
	Button.TextColor3 = Color3.fromRGB(230,230,230)
	Button.TextSize = 15
	Button.AutoButtonColor = false

	Instance.new("UICorner",Button).CornerRadius = UDim.new(0,10)

	local Page = Instance.new("ScrollingFrame")
	Page.Parent = Pages
	Page.Name = Name.."Page"
	Page.Size = UDim2.fromScale(1,1)
	Page.CanvasSize = UDim2.new()
	Page.BackgroundTransparency = 1
	Page.BorderSizePixel = 0
	Page.ScrollBarThickness = 5
	Page.Visible = false

	Library.Tabs[Name] = {
		Button = Button,
		Page = Page
	}

	return Library.Tabs[Name]

end
