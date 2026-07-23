-- التأكد من تشغيل واجهة المستخدم الأساسية
local CoreGui = game:GetService("CoreGui")
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Player = Players.LocalPlayer

-- تدمير أي واجهة قديمة لنفس السكربت عشان ميتكررش
if CoreGui:FindFirstChild("FoxScriptGui") then
    CoreGui.FoxScriptGui:Destroy()
end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "FoxScriptGui"
ScreenGui.Parent = CoreGui

-- ==========================================
-- 1. نافذة الترحيب (نورت السكربت للمطور Fox)
-- ==========================================
local WelcomeFrame = Instance.new("Frame")
WelcomeFrame.Size = UDim2.new(0, 320, 0, 180)
WelcomeFrame.Position = UDim2.new(0.5, -160, 0.5, -90)
WelcomeFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
WelcomeFrame.BorderSizePixel = 0
WelcomeFrame.Parent = ScreenGui

local UICornerW = Instance.new("UICorner")
UICornerW.CornerRadius = UDim.new(0, 12)
UICornerW.Parent = WelcomeFrame

local WelcomeText = Instance.new("TextLabel")
WelcomeText.Size = UDim2.new(1, -20, 0, 80)
WelcomeText.Position = UDim2.new(0, 10, 0, 20)
WelcomeText.BackgroundTransparency = 1
WelcomeText.TextColor3 = Color3.fromRGB(255, 255, 255)
WelcomeText.TextSize = 18
WelcomeText.Font = Enum.Font.GothamBold
WelcomeText.Text = "نورت السكربت يا عمدة!\nتم التطوير بواسطة Fox"
WelcomeText.TextWrapped = true

local NextButton = Instance.new("TextButton")
NextButton.Size = UDim2.new(0, 140, 0, 40)
NextButton.Position = UDim2.new(0.5, -70, 0.75, 0)
NextButton.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
NextButton.TextColor3 = Color3.fromRGB(255, 255, 255)
NextButton.TextSize = 16
NextButton.Font = Enum.Font.GothamBold
NextButton.Text = "التالي"
NextButton.Parent = WelcomeFrame

local UICornerBtn = Instance.new("UICorner")
UICornerBtn.CornerRadius = UDim.new(0, 8)
UICornerBtn.Parent = NextButton

-- ==========================================
-- 2. القائمة الرئيسية (Fly & Noclip)
-- ==========================================
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 260, 0, 220)
MainFrame.Position = UDim2.new(0.5, -130, 0.5, -110)
MainFrame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
MainFrame.BorderSizePixel = 0
MainFrame.Visible = false
MainFrame.Parent = ScreenGui

local UICornerM = Instance.new("UICorner")
UICornerM.CornerRadius = UDim.new(0, 12)
UICornerM.Parent = MainFrame

local TitleLabel = Instance.new("TextLabel")
TitleLabel.Size = UDim2.new(1, 0, 0, 40)
TitleLabel.BackgroundTransparency = 1
TitleLabel.TextColor3 = Color3.fromRGB(255, 215, 0)
TitleLabel.TextSize = 18
TitleLabel.Font = Enum.Font.GothamBold
TitleLabel.Text = "قائمة هك Fox للباركور"
TitleLabel.Parent = MainFrame

-- زر Fly (تشغيل / إيقاف)
local FlyButton = Instance.new("TextButton")
FlyButton.Size = UDim2.new(0, 220, 0, 45)
FlyButton.Position = UDim2.new(0.5, -110, 0, 60)
FlyButton.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
FlyButton.TextColor3 = Color3.fromRGB(255, 255, 255)
FlyButton.TextSize = 15
FlyButton.Font = Enum.Font.GothamBold
FlyButton.Text = "Fly: OFF"
FlyButton.Parent = MainFrame

local UICornerFly = Instance.new("UICorner")
UICornerFly.CornerRadius = UDim.new(0, 8)
UICornerFly.Parent = FlyButton

-- زر Noclip (اختراق الجدران)
local NoclipButton = Instance.new("TextButton")
NoclipButton.Size = UDim2.new(0, 220, 0, 45)
NoclipButton.Position = UDim2.new(0.5, -110, 0, 125)
NoclipButton.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
NoclipButton.TextColor3 = Color3.fromRGB(255, 255, 255)
NoclipButton.TextSize = 15
NoclipButton.Font = Enum.Font.GothamBold
NoclipButton.Text = "Noclip: OFF"
NoclipButton.Parent = MainFrame

local UICornerNoclip = Instance.new("UICorner")
UICornerNoclip.CornerRadius = UDim.new(0, 8)
UICornerNoclip.Parent = NoclipButton

-- زر التالي يظهر القائمة ويخفي الترحيب
NextButton.MouseButton1Click:Connect(function()
    WelcomeFrame.Visible = false
    MainFrame.Visible = true
end)

-- ==========================================
-- برمجية الطيران (Fly System)
-- ==========================================
local flying = false
local flySpeed = 50
local bv, bg

FlyButton.MouseButton1Click:Connect(function()
    flying = not flying
    local char = Player.Character
    if not char or not char:FindFirstChild("HumanoidRootPart") then return end
    
    if flying then
        FlyButton.Text = "Fly: ON"
        FlyButton.BackgroundColor3 = Color3.fromRGB(50, 180, 50)
        
        local rootPart = char.HumanoidRootPart
        bv = Instance.new("BodyVelocity")
        bv.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
        bv.Velocity = Vector3.new(0, 0, 0)
        bv.Parent = rootPart
        
        bg = Instance.new("BodyGyro")
        bg.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
        bg.CFrame = rootPart.CFrame
        bg.Parent = rootPart
        
        task.spawn(function()
            while flying and char and char:FindFirstChild("HumanoidRootPart") do
                bg.CFrame = workspace.CurrentCamera.CFrame
                bv.Velocity = workspace.CurrentCamera.CFrame.LookVector * flySpeed
                TaskWait = RunService.RenderStepped:Wait()
            end
        end)
    else
        FlyButton.Text = "Fly: OFF"
        FlyButton.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
        if bv then bv:Destroy() end
        if bg then bg:Destroy() end
    end
end)

-- ==========================================
-- برمجية اختراق الجدران (Noclip System)
-- ==========================================
local noclipping = false

NoclipButton.MouseButton1Click:Connect(function()
    noclipping = not noclipping
    if noclipping then
        NoclipButton.Text = "Noclip: ON"
        NoclipButton.BackgroundColor3 = Color3.fromRGB(50, 180, 50)
    else
        NoclipButton.Text = "Noclip: OFF"
        NoclipButton.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
    end
end)

RunService.Stepped:Connect(function()
    if noclipping then
        local char = Player.Character
        if char then
            for _, part in ipairs(char:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end
        end
    end
end)
