local Window = Rayfield:CreateWindow({
   Name = "A'l HUB",
   Icon = 0, -- Icon in Topbar. Can use Lucide Icons (string) or Roblox Image (number). 0 to use no icon (default).
   LoadingTitle = "Carregando A'l HUB",
   LoadingSubtitle = "by A'L",
   ShowText = "Hub A'l", -- for mobile users to unhide Rayfield, change if you'd like
   Theme = "Amethyst", -- Check https://docs.sirius.menu/rayfield/configuration/themes

   ToggleUIKeybind = "L", -- The keybind to toggle the UI visibility (string like "K" or Enum.KeyCode)

   DisableRayfieldPrompts = false,
   DisableBuildWarnings = false, -- Prevents Rayfield from emitting warnings when the script has a version mismatch with the interface.

   ConfigurationSaving = {
      Enabled = true,
      FolderName = nil, -- Create a custom folder for your hub/game
      FileName = "Hub A'l"
   },


local mainTab = Window:CreateTab("MainTab", 4483362458) -- Title, Image


Rayfield:Notify({
   Title = "A'l Hub carregando...",
   Content = "Criado por A'l",
   Duration = 6.5,
   Image = 4483362458,
})


local Button = mainTab:CreateButton({
   Name = "Button",
   Callback = function()
   print( Hello, world)
   end,
})


local fov = Drawing.new("Circle")
fov.Visible = true
fov.Radius = 100
fov.Color = Color3.fromRGB(255, 255, 0)
fov.Thickness = 2
fov.Filled = false

game:GetService("RunService").RenderStepped:Connect(function()
   local mouse = game:GetService("UserInputService"):GetMouseLocation()
   fov.Position = Vector2.new(mouse.X, mouse.Y)
end)

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer

local infJump = false

MovementTab:CreateToggle({
   Name = "WalkSpeed Boost",
   CurrentValue = false,
   Flag = "WalkSpeed",
   Callback = function(Value)
      local char = LocalPlayer.Character
      if char and char:FindFirstChild("Humanoid") then
         char.Humanoid.WalkSpeed = Value and 32 or 16
      end
   end,
})

MovementTab:CreateToggle({
   Name = "Infinite Jump",
   CurrentValue = false,
   Flag = "InfJump",
   Callback = function(Value)
      infJump = Value
   end,
})

UIS.JumpRequest:Connect(function()
   if infJump then
      local hum = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid")
      if hum then
         hum:ChangeState(Enum.HumanoidStateType.Jumping)
      end
   end
end)

local fovCircle = Drawing.new("Circle")
fovCircle.Visible = true
fovCircle.Radius = 100
fovCircle.Color = Color3.fromRGB(255,255,0)
fovCircle.Thickness = 2
fovCircle.Filled = false

local fovSize = 100
local aimEnabled = false
local aimPart = "Head" -- ou "HumanoidRootPart"

AimTab:CreateToggle({
   Name = "Ativar Aim Assist",
   CurrentValue = false,
   Flag = "AimAssist",
   Callback = function(Value)
      aimEnabled = Value
   end,
})

AimTab:CreateSlider({
   Name = "FOV Size",
   Range = {50, 300},
   Increment = 10,
   CurrentValue = 100,
   Flag = "FOV",
   Callback = function(Value)
      fovSize = Value
      fovCircle.Radius = Value
   end,
})

AimTab:CreateDropdown({
   Name = "Parte do corpo",
   Options = {"Head","HumanoidRootPart"},
   CurrentOption = {"Head"},
   Flag = "AimPart",
   Callback = function(Option)
      aimPart = Option[1]
   end,
})

local RunService = game:GetService("RunService")

RunService.RenderStepped:Connect(function()
   local mouse = UIS:GetMouseLocation()
   fovCircle.Position = Vector2.new(mouse.X, mouse.Y)

   if not aimEnabled then return end

   local closestPlayer = nil
   local shortestDist = fovSize

   for _, player in pairs(Players:GetPlayers()) do
      if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild(aimPart) then
         local part = player.Character[aimPart]
         local screenPos, onScreen = workspace.CurrentCamera:WorldToViewportPoint(part.Position)

         if onScreen then
            local dist = (Vector2.new(screenPos.X, screenPos.Y) - Vector2.new(mouse.X, mouse.Y)).Magnitude

            if dist < shortestDist then
               shortestDist = dist
               closestPlayer = part
            end
         end
      end
   end

   if closestPlayer then
      workspace.CurrentCamera.CFrame = CFrame.new(
         workspace.CurrentCamera.CFrame.Position,
         closestPlayer.Position
      )
   end
end)

local espEnabled = false

VisualTab:CreateToggle({
   Name = "ESP Box",
   CurrentValue = false,
   Flag = "ESP",
   Callback = function(Value)
      espEnabled = Value

      for _, player in pairs(Players:GetPlayers()) do
         if player ~= LocalPlayer and player.Character then
            local highlight = player.Character:FindFirstChild("Highlight") or Instance.new("Highlight")
            highlight.FillColor = Color3.fromRGB(255,255,0)
            highlight.Parent = player.Character
            highlight.Enabled = Value
         end
      end
   end,
})

KillTab:CreateInput({
   Name = "Nome do Player",
   PlaceholderText = "Digite o nome",
   RemoveTextAfterFocusLost = false,
   Callback = function(Text)
      game.ReplicatedStorage.KillPlayer:FireServer(Text)
   end,
})end,
})
