local Players = game:GetService("Players")  
local ReplicatedStorage = game:GetService("ReplicatedStorage")  
local RunService = game:GetService("RunService")  
local UserInputService = game:GetService("UserInputService")  
  
local player = Players.LocalPlayer  
local character = player.Character or player.CharacterAdded:Wait()  
local humanoid = character:WaitForChild("Humanoid")  
  
local flashTeleportEvent = ReplicatedStorage:WaitForChild("FlashTeleportEvent")  
  
local brainRotPart = nil  
local lastTeleport = 0  
local DEBOUNCE = 0.1  -- Adjust as needed  
  
local function onFlashTeleport()  
    local now = tick()  
    if now - lastTeleport >= DEBOUNCE then  
        flashTeleportEvent:FireServer()  
        lastTeleport = now  
    end  
end  
  
local function setupCharacter(newCharacter)  
    character = newCharacter  
    humanoid = character:WaitForChild("Humanoid")  
      
    local tool = script.Parent  
    local equipped = false  
      
    tool.Equipped:Connect(function()  
        equipped = true  
    end)  
      
    tool.Unequipped:Connect(function()  
        equipped = false  
    end)  
      
    RunService.RenderStepped:Connect(function()  
        if equipped then  
            onFlashTeleport()  
        end  
    end)  
      
    -- Touch detection  
    character.Touched:Connect(function(part)  
        if part.Name == "BrainRot" then  
            brainRotPart = part  
        end  
    end)  
      
    -- More reliable than TouchEnded for this use case  
    RunService.Heartbeat:Connect(function()  
        if brainRotPart then  
            local root = character:FindFirstChild("HumanoidRootPart")  
            if root and (root.Position - brainRotPart.Position).Magnitude > 20 then  
                brainRotPart = nil  
            end  
        end  
    end)  
end  
  
-- Initial + Respawn handling  
setupCharacter(character)  
player.CharacterAdded:Connect(setupCharacter)  
  
-- E key teleport  
UserInputService.InputBegan:Connect(function(input)  
    if input.KeyCode == Enum.KeyCode.E then  
        if brainRotPart then  
            local root = character:FindFirstChild("HumanoidRootPart")  
            if root then  
                root.CFrame = brainRotPart.CFrame  
            end  
        end  
    end  
end)  
