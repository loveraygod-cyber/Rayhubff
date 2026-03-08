-- RAY AIM HUB V3

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local RunService = game:GetService("RunService")

local AimEnabled = false
local ESPEnabled = false
local FOV = 150
local Smoothness = 0.15
local TargetPart = "Head"

-- FOV CIRCLE
local circle = Drawing.new("Circle")
circle.Visible = true
circle.Color = Color3.fromRGB(170,0,255)
circle.Thickness = 2
circle.NumSides = 100
circle.Radius = FOV
circle.Filled = false
circle.Transparency = 1

-- WALL CHECK
function WallCheck(part)

    local origin = Camera.CFrame.Position
    local direction = (part.Position - origin)

    local params = RaycastParams.new()
    params.FilterDescendantsInstances = {LocalPlayer.Character}
    params.FilterType = Enum.RaycastFilterType.Blacklist

    local ray = workspace:Raycast(origin,direction,params)

    if ray then
        if ray.Instance:IsDescendantOf(part.Parent) then
            return true
        end
    end

    return false
end

-- GET CLOSEST
function GetClosest()

    local closest = nil
    local shortest = FOV

    for _,v in pairs(Players:GetPlayers()) do

        if v ~= LocalPlayer
        and v.Team ~= LocalPlayer.Team
        and v.Character
        and v.Character:FindFirstChild(TargetPart)
        and v.Character:FindFirstChild("Humanoid")
        and v.Character.Humanoid.Health > 0 then

            local part = v.Character[TargetPart]

            local pos,visible = Camera:WorldToViewportPoint(part.Position)

            if visible then

                local dist = (Vector2.new(pos.X,pos.Y) -
                Vector2.new(Camera.ViewportSize.X/2,Camera.ViewportSize.Y/2)).Magnitude

                if dist < shortest and WallCheck(part) then
                    shortest = dist
                    closest = part
                end

            end

        end

    end

    return closest
end

-- GUI
local gui = Instance.new("ScreenGui",game.CoreGui)

local frame = Instance.new("Frame",gui)
frame.Size = UDim2.new(0,240,0,230)
frame.Position = UDim2.new(0,100,0,200)
frame.BackgroundColor3 = Color3.fromRGB(25,25,25)
frame.Active = true
frame.Draggable = true

local title = Instance.new("TextLabel",frame)
title.Size = UDim2.new(1,0,0,30)
title.Text = "Ray Aim Hub"
title.TextColor3 = Color3.new(1,1,1)
title.BackgroundColor3 = Color3.fromRGB(90,0,130)

-- AIM TOGGLE
local toggle = Instance.new("TextButton",frame)
toggle.Size = UDim2.new(0,200,0,35)
toggle.Position = UDim2.new(0,20,0,40)
toggle.Text = "Aim : OFF"
toggle.BackgroundColor3 = Color3.fromRGB(45,45,45)
toggle.TextColor3 = Color3.new(1,1,1)

toggle.MouseButton1Click:Connect(function()

AimEnabled = not AimEnabled
toggle.Text = AimEnabled and "Aim : ON" or "Aim : OFF"

end)

-- TARGET
local targetBtn = Instance.new("TextButton",frame)
targetBtn.Size = UDim2.new(0,200,0,35)
targetBtn.Position = UDim2.new(0,20,0,80)
targetBtn.Text = "Target : Head"
targetBtn.BackgroundColor3 = Color3.fromRGB(45,45,45)
targetBtn.TextColor3 = Color3.new(1,1,1)

targetBtn.MouseButton1Click:Connect(function()

if TargetPart == "Head" then
TargetPart = "HumanoidRootPart"
targetBtn.Text = "Target : Body"
else
TargetPart = "Head"
targetBtn.Text = "Target : Head"
end

end)

-- ESP TOGGLE
local espBtn = Instance.new("TextButton",frame)
espBtn.Size = UDim2.new(0,200,0,35)
espBtn.Position = UDim2.new(0,20,0,120)
espBtn.Text = "ESP : OFF"
espBtn.BackgroundColor3 = Color3.fromRGB(45,45,45)
espBtn.TextColor3 = Color3.new(1,1,1)

espBtn.MouseButton1Click:Connect(function()

ESPEnabled = not ESPEnabled
espBtn.Text = ESPEnabled and "ESP : ON" or "ESP : OFF"

end)

-- FOV BOX
local box = Instance.new("TextBox",frame)
box.Size = UDim2.new(0,200,0,35)
box.Position = UDim2.new(0,20,0,160)
box.Text = "150"
box.BackgroundColor3 = Color3.fromRGB(45,45,45)
box.TextColor3 = Color3.new(1,1,1)

box.FocusLost:Connect(function()

local num = tonumber(box.Text)
if num then
FOV = num
end

end)

-- MINIMIZE
local minimize = Instance.new("TextButton",frame)
minimize.Size = UDim2.new(0,30,0,30)
minimize.Position = UDim2.new(1,-30,0,0)
minimize.Text = "-"
minimize.BackgroundColor3 = Color3.fromRGB(70,0,110)
minimize.TextColor3 = Color3.new(1,1,1)

local minimized = false

minimize.MouseButton1Click:Connect(function()

minimized = not minimized

for _,v in pairs(frame:GetChildren()) do
if v:IsA("TextButton") or v:IsA("TextBox") then
if v ~= minimize then
v.Visible = not minimized
end
end
end

frame.Size = minimized and UDim2.new(0,240,0,30) or UDim2.new(0,240,0,230)

end)

-- ESP TABLE
local ESPTable = {}

function CreateESP(player)

if player == LocalPlayer then return end

local box = Drawing.new("Square")
box.Visible = false
box.Color = Color3.fromRGB(255,0,0)
box.Thickness = 2
box.Filled = false

local hp = Drawing.new("Text")
hp.Size = 13
hp.Center = true
hp.Outline = true
hp.Color = Color3.new(1,1,1)
hp.Visible = false

ESPTable[player] = {box,hp}

end

for _,p in pairs(Players:GetPlayers()) do
CreateESP(p)
end

Players.PlayerAdded:Connect(CreateESP)

-- LOOP
RunService.RenderStepped:Connect(function()

local center = Vector2.new(Camera.ViewportSize.X/2,Camera.ViewportSize.Y/2)

circle.Position = center
circle.Radius = FOV

local target = GetClosest()

circle.Color = target and Color3.fromRGB(255,0,0) or Color3.fromRGB(170,0,255)

if AimEnabled and target then

local new = CFrame.new(Camera.CFrame.Position,target.Position)
Camera.CFrame = Camera.CFrame:Lerp(new,Smoothness)

end

-- ESP UPDATE
for player,esp in pairs(ESPTable) do

local box = esp[1]
local hp = esp[2]

if ESPEnabled
and player ~= LocalPlayer
and player.Team ~= LocalPlayer.Team
and player.Character
and player.Character:FindFirstChild("HumanoidRootPart")
and player.Character:FindFirstChild("Humanoid") then

local hrp = player.Character.HumanoidRootPart
local humanoid = player.Character.Humanoid

local pos,visible = Camera:WorldToViewportPoint(hrp.Position)

if visible then

box.Size = Vector2.new(40,60)
box.Position = Vector2.new(pos.X-20,pos.Y-30)
box.Visible = true

hp.Text = "HP : "..math.floor(humanoid.Health)
hp.Position = Vector2.new(pos.X,pos.Y-40)
hp.Visible = true

else

box.Visible = false
hp.Visible = false

end

else

box.Visible = false
hp.Visible = false

end

end

end)
