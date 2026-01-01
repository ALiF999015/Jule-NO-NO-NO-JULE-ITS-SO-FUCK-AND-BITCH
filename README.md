-- Load Rayfield UI
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "👁️ Anomaly ESP | ReyX",
   LoadingTitle = "Anomaly Detection System",
   LoadingSubtitle = "by ReyX",
   ConfigurationSaving = {
      Enabled = true,
      FolderName = "AnomalyESP",
      FileName = "Config"
   },
   Discord = {
      Enabled = true,
      Invite = "G4n8yzBx2J",
      RememberJoins = true
   },
   KeySystem = false,
})

-- Variables
local ESPEnabled = false
local ESPColor = Color3.new(1, 0, 0)
local TextSize = 16
local TracersEnabled = false
local BoxESPEnabled = false
local DistanceEnabled = false
local NametagEnabled = true
local SkeletonEnabled = false
local ChamsEnabled = false
local MaxDistance = 5000
local ActiveESPs = {}

local NPCs = game:GetService("ReplicatedStorage").NPCStore
local Target = {NPCs.BikeGhost, NPCs.CarGhost, NPCs.Anomali}
local ModelNames = {}

local Player = game.Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- Scan for target models
for _, Folder in ipairs(Target) do
    for _, Descendant in ipairs(Folder:GetDescendants()) do
        if Descendant:IsA("Model") then
            ModelNames[Descendant.Name] = true
        end
    end
end

-- ESP Function
local function CreateESP(TargetModel)
    if not ESPEnabled then return end
    if TargetModel:FindFirstChild("AnomalyBillboard") then return end
    
    local RootPart = TargetModel:FindFirstChild("HumanoidRootPart") or TargetModel.PrimaryPart or TargetModel:FindFirstChildWhichIsA("BasePart")
    if not RootPart then return end
    
    -- 1. Billboard GUI (Nametag)
    if NametagEnabled then
        local Billboard = Instance.new("BillboardGui")
        Billboard.Name = "AnomalyBillboard"
        Billboard.Size = UDim2.new(0, 200, 0, 50)
        Billboard.StudsOffset = Vector3.new(0, 3, 0)
        Billboard.AlwaysOnTop = true
        Billboard.Adornee = RootPart
        Billboard.Parent = TargetModel

        local TextLabel = Instance.new("TextLabel")
        TextLabel.Name = "NameLabel"
        TextLabel.Size = UDim2.new(1, 0, 1, 0)
        TextLabel.BackgroundTransparency = 1
        TextLabel.Text = "⚠️ ANOMALY (" .. TargetModel.Name .. ")"
        TextLabel.TextColor3 = ESPColor
        TextLabel.TextSize = TextSize
        TextLabel.Font = Enum.Font.SourceSansBold
        TextLabel.TextStrokeTransparency = 0.5
        TextLabel.Parent = Billboard
    end
    
    -- 2. Box ESP (Highlight)
    if BoxESPEnabled then
        local Highlight = Instance.new("Highlight")
        Highlight.Name = "AnomalyHighlight"
        Highlight.FillColor = ESPColor
        Highlight.OutlineColor = ESPColor
        Highlight.FillTransparency = 0.5
        Highlight.OutlineTransparency = 0
        Highlight.Parent = TargetModel
    end
    
    -- 3. Tracer Lines
    if TracersEnabled then
        local Tracer = Instance.new("Beam")
        Tracer.Name = "AnomalyTracer"
        Tracer.Color = ColorSequence.new(ESPColor)
        Tracer.Width0 = 0.1
        Tracer.Width1 = 0.1
        Tracer.FaceCamera = true
        
        local Att0 = Instance.new("Attachment")
        Att0.Name = "TracerAttachment0"
        Att0.Parent = Camera
        
        local Att1 = Instance.new("Attachment")
        Att1.Name = "TracerAttachment1"
        Att1.Parent = RootPart
        
        Tracer.Attachment0 = Att0
        Tracer.Attachment1 = Att1
        Tracer.Parent = RootPart
    end
    
    -- 4. Distance Display
    if DistanceEnabled then
        local Billboard = TargetModel:FindFirstChild("AnomalyBillboard")
        if Billboard then
            local DistanceLabel = Instance.new("TextLabel")
            DistanceLabel.Name = "DistanceLabel"
            DistanceLabel.Size = UDim2.new(1, 0, 0.4, 0)
            DistanceLabel.Position = UDim2.new(0, 0, 0.6, 0)
            DistanceLabel.BackgroundTransparency = 1
            DistanceLabel.Text = "0m"
            DistanceLabel.TextColor3 = Color3.new(1, 1, 1)
            DistanceLabel.TextSize = TextSize - 4
            DistanceLabel.Font = Enum.Font.SourceSans
            DistanceLabel.TextStrokeTransparency = 0.5
            DistanceLabel.Parent = Billboard
        end
    end
    
    -- 6. Skeleton ESP
    if SkeletonEnabled and TargetModel:FindFirstChild("Humanoid") then
        local function CreateSkeletonLine(part1, part2)
            if not part1 or not part2 then return end
            
            local Beam = Instance.new("Beam")
            Beam.Name = "SkeletonBeam"
            Beam.Color = ColorSequence.new(ESPColor)
            Beam.Width0 = 0.2
            Beam.Width1 = 0.2
            Beam.FaceCamera = true
            
            local Att0 = Instance.new("Attachment")
            Att0.Parent = part1
            
            local Att1 = Instance.new("Attachment")
            Att1.Parent = part2
            
            Beam.Attachment0 = Att0
            Beam.Attachment1 = Att1
            Beam.Parent = part1
        end
        
        local Head = TargetModel:FindFirstChild("Head")
        local Torso = TargetModel:FindFirstChild("Torso") or TargetModel:FindFirstChild("UpperTorso")
        local LeftArm = TargetModel:FindFirstChild("Left Arm") or TargetModel:FindFirstChild("LeftUpperArm")
        local RightArm = TargetModel:FindFirstChild("Right Arm") or TargetModel:FindFirstChild("RightUpperArm")
        local LeftLeg = TargetModel:FindFirstChild("Left Leg") or TargetModel:FindFirstChild("LeftUpperLeg")
        local RightLeg = TargetModel:FindFirstChild("Right Leg") or TargetModel:FindFirstChild("RightUpperLeg")
        
        if Torso then
            if Head then CreateSkeletonLine(Torso, Head) end
            if LeftArm then CreateSkeletonLine(Torso, LeftArm) end
            if RightArm then CreateSkeletonLine(Torso, RightArm) end
            if LeftLeg then CreateSkeletonLine(Torso, LeftLeg) end
            if RightLeg then CreateSkeletonLine(Torso, RightLeg) end
        end
    end
    
    -- 7. Chams
    if ChamsEnabled then
        for _, part in ipairs(TargetModel:GetDescendants()) do
            if part:IsA("BasePart") then
                local Chams = Instance.new("SurfaceGui")
                Chams.Name = "Chams"
                Chams.Face = Enum.NormalId.Front
                Chams.AlwaysOnTop = true
                Chams.Parent = part
                
                local Frame = Instance.new("Frame")
                Frame.Size = UDim2.new(1, 0, 1, 0)
                Frame.BackgroundColor3 = ESPColor
                Frame.BackgroundTransparency = 0.3
                Frame.BorderSizePixel = 0
                Frame.Parent = Chams
                
                -- Clone untuk semua faces
                for _, face in pairs(Enum.NormalId:GetEnumItems()) do
                    if face ~= Enum.NormalId.Front then
                        local ChamsClone = Chams:Clone()
                        ChamsClone.Face = face
                        ChamsClone.Parent = part
                    end
                end
            end
        end
    end
    
    table.insert(ActiveESPs, {Model = TargetModel})
end

-- Remove ESP
local function RemoveESP(TargetModel)
    local Billboard = TargetModel:FindFirstChild("AnomalyBillboard")
    if Billboard then Billboard:Destroy() end
    
    local Highlight = TargetModel:FindFirstChild("AnomalyHighlight")
    if Highlight then Highlight:Destroy() end
    
    for _, desc in ipairs(TargetModel:GetDescendants()) do
        if desc.Name == "AnomalyTracer" or desc.Name == "TracerAttachment0" or desc.Name == "TracerAttachment1" or desc.Name == "SkeletonBeam" or desc.Name == "Chams" then
            desc:Destroy()
        end
    end
end

local function RemoveAllESPs()
    for _, Data in ipairs(ActiveESPs) do
        if Data.Model then
            RemoveESP(Data.Model)
        end
    end
    ActiveESPs = {}
end

local function RefreshESPs()
    RemoveAllESPs()
    if ESPEnabled then
        for _, Child in ipairs(workspace:GetChildren()) do
            if Child:IsA("Model") and ModelNames[Child.Name] then
                CreateESP(Child)
            end
        end
    end
end

-- Update Distance
game:GetService("RunService").RenderStepped:Connect(function()
    if not DistanceEnabled or not Player.Character then return end
    
    local PlayerPos = Player.Character:FindFirstChild("HumanoidRootPart")
    if not PlayerPos then return end
    
    for _, Data in ipairs(ActiveESPs) do
        if Data.Model then
            local Billboard = Data.Model:FindFirstChild("AnomalyBillboard")
            if Billboard then
                local DistanceLabel = Billboard:FindFirstChild("DistanceLabel")
                local RootPart = Data.Model:FindFirstChild("HumanoidRootPart") or Data.Model.PrimaryPart
                
                if DistanceLabel and RootPart then
                    local Distance = (PlayerPos.Position - RootPart.Position).Magnitude
                    DistanceLabel.Text = "📏 " .. math.floor(Distance) .. "m"
                    
                    if Distance > MaxDistance then
                        Billboard.Enabled = false
                    else
                        Billboard.Enabled = true
                    end
                end
            end
        end
    end
end)

-- Create Tabs
local MainTab = Window:CreateTab("👁️ Main ESP", 4483362458)
local FeaturesTab = Window:CreateTab("⭐ Features", 4483362458)
local SettingsTab = Window:CreateTab("⚙️ Settings", 4483362458)
local InfoTab = Window:CreateTab("ℹ️ Info", 4483362458)

-- Main Tab Toggles
local MainSection = MainTab:CreateSection("ESP Controls")

local EnableToggle = MainTab:CreateToggle({
   Name = "1️⃣ Enable ESP",
   CurrentValue = false,
   Flag = "EnableESP",
   Callback = function(Value)
      ESPEnabled = Value
      if Value then
         Rayfield:Notify({
            Title = "🎯 Anomaly ESP",
            Content = "ESP Activated! Watch for anomalies",
            Duration = 3,
            Image = 4483362458,
         })
         RefreshESPs()
      else
         RemoveAllESPs()
         Rayfield:Notify({
            Title = "🔴 Anomaly ESP",
            Content = "ESP Deactivated",
            Duration = 2,
            Image = 4483362458,
         })
      end
   end,
})

local BoxToggle = MainTab:CreateToggle({
   Name = "2️⃣ Box ESP (Highlight)",
   CurrentValue = false,
   Flag = "BoxESP",
   Callback = function(Value)
      BoxESPEnabled = Value
      RefreshESPs()
   end,
})

local TracerToggle = MainTab:CreateToggle({
   Name = "3️⃣ Tracer Lines",
   CurrentValue = false,
   Flag = "Tracers",
   Callback = function(Value)
      TracersEnabled = Value
      RefreshESPs()
   end,
})

local DistanceToggle = MainTab:CreateToggle({
   Name = "4️⃣ Distance Display",
   CurrentValue = false,
   Flag = "Distance",
   Callback = function(Value)
      DistanceEnabled = Value
      RefreshESPs()
   end,
})

-- Features Tab
local FeaturesSection = FeaturesTab:CreateSection("Additional Features")

local SkeletonToggle = FeaturesTab:CreateToggle({
   Name = "6️⃣ Skeleton ESP",
   CurrentValue = false,
   Flag = "Skeleton",
   Callback = function(Value)
      SkeletonEnabled = Value
      RefreshESPs()
   end,
})

local ChamsToggle = FeaturesTab:CreateToggle({
   Name = "7️⃣ Chams (Wallhack)",
   CurrentValue = false,
   Flag = "Chams",
   Callback = function(Value)
      ChamsEnabled = Value
      RefreshESPs()
   end,
})

local NametagToggle = FeaturesTab:CreateToggle({
   Name = "Show Nametags",
   CurrentValue = true,
   Flag = "Nametags",
   Callback = function(Value)
      NametagEnabled = Value
      RefreshESPs()
   end,
})

-- Settings Tab
local SettingsSection = SettingsTab:CreateSection("ESP Customization")

local ColorPicker = SettingsTab:CreateColorPicker({
   Name = "ESP Color",
   Color = Color3.new(1, 0, 0),
   Flag = "ESPColor",
   Callback = function(Value)
      ESPColor = Value
      RefreshESPs()
   end
})

local TextSlider = SettingsTab:CreateSlider({
   Name = "Text Size",
   Range = {10, 30},
   Increment = 1,
   CurrentValue = 16,
   Flag = "TextSize",
   Callback = function(Value)
      TextSize = Value
      RefreshESPs()
   end,
})

local DistanceSlider = SettingsTab:CreateSlider({
   Name = "Max Render Distance",
   Range = {500, 10000},
   Increment = 100,
   CurrentValue = 5000,
   Flag = "MaxDistance",
   Callback = function(Value)
      MaxDistance = Value
   end,
})

local RefreshButton = SettingsTab:CreateButton({
   Name = "🔄 Refresh All ESP",
   Callback = function()
      RefreshESPs()
      Rayfield:Notify({
         Title = "✅ ESP Refreshed",
         Content = "All ESP elements have been updated!",
         Duration = 2,
         Image = 4483362458,
      })
   end,
})

local ClearButton = SettingsTab:CreateButton({
   Name = "🗑️ Clear All ESP",
   Callback = function()
      RemoveAllESPs()
      Rayfield:Notify({
         Title = "🗑️ ESP Cleared",
         Content = "All ESP elements removed",
         Duration = 2,
         Image = 4483362458,
      })
   end,
})

-- Info Tab
local InfoSection = InfoTab:CreateSection("Script Information")

InfoTab:CreateParagraph({Title = "Anomaly ESP v2.0", Content = "Advanced ESP system for anomaly detection\nCreated by ReyX"})

InfoTab:CreateParagraph({Title = "Active Features", Content = "1️⃣ Enable ESP\n2️⃣ Box Highlight\n3️⃣ Tracer Lines\n4️⃣ Distance Display\n6️⃣ Skeleton ESP\n7️⃣ Chams Wallhack"})

InfoTab:CreateParagraph({Title = "Detected Anomalies", Content = "• BikeGhost\n• CarGhost\n• Anomali"})

InfoTab:CreateParagraph({Title = "⚠️ Important Note", Content = "This ESP system is not 100% accurate. Always use the in-game eyes feature as a backup method for detecting anomalies."})

InfoTab:CreateButton({
   Name = "📱 Join Discord",
   Callback = function()
      Rayfield:Notify({
         Title = "Discord",
         Content = "discord.gg/G4n8yzBx2J",
         Duration = 5,
         Image = 4483362458,
      })
   end,
})

-- Auto-detect new anomalies
workspace.ChildAdded:Connect(function(NewChild)
    task.wait(0.1)
    if NewChild:IsA("Model") and ModelNames[NewChild.Name] then
        if ESPEnabled then
            CreateESP(NewChild)
            Rayfield:Notify({
               Title = "🚨 New Anomaly Detected!",
               Content = "Type: " .. NewChild.Name,
               Duration = 3,
               Image = 4483362458,
            })
        end
    end
end)

-- Initial notification
Rayfield:Notify({
   Title = "✅ Anomaly ESP Loaded",
   Content = "Script by ReyX | Features: 1-4, 6-7",
   Duration = 5,
   Image = 4483362458,
})

warn("============================================")
warn("✅ Anomaly ESP v2.0 Successfully Loaded!")
warn("============================================")
warn("Features Available:")
warn("1️⃣ Enable ESP - Master Toggle")
warn("2️⃣ Box ESP - Highlight Boxes")
warn("3️⃣ Tracer Lines - Camera to Target")
warn("4️⃣ Distance Display - Show Distance")
warn("6️⃣ Skeleton ESP - Body Structure")
warn("7️⃣ Chams - Wallhack Overlay")
warn("============================================")
warn("Created by: ReyX")
warn("Discord: discord.gg/G4n8yzBx2J")
warn("============================================")
