local a = Instance.new("ScreenGui")

local player = game.Players.LocalPlayer 
local character = player.Character or player.CharacterAdded:Wait() 
local humanoid = character:FindFirstChildOfClass("Humanoid") 
local humanoidrootpart = character:WaitForChild("HumanoidRootPart") 
a.Parent = player:WaitForChild("PlayerGui")

local o = Instance.new("ScrollingFrame")
o.Position = UDim2.new(0, 700, 0, 0)
o.Size = UDim2.new(0, 150, 0, 200)
o.Transparency = 0.5
o.Parent = a

local contador
contador  = 0
local i = Instance.new("TextButton")

i.Text = "kill players menu"
i.Position = UDim2.new(0, 0, 0, 0)
i.Size = UDim2.new(0, 150, 0, 50)
i.Parent = o



for _, otherplayer in pairs(game.Players:GetPlayers()) do
contador = contador + 50
local othercharacter = otherplayer.Character or otherplayer.CharacterAdded:Wait() 
local otherhumanoidrootpart = othercharacter:WaitForChild("HumanoidRootPart") 
local otherhumanoid = othercharacter:FindFirstChildOfClass("Humanoid") 

local  u = Instance.new("TextButton")
u.Position = UDim2.new(0, 0, 0, contador)
u.Size = UDim2.new(0, 150, 0, 50)
u.Parent = o 
u.Text = otherplayer.Name
u.MouseButton1Click:Connect(function()




local b = player:WaitForChild("Backpack")
local c = b:FindFirstChild("Couch")

if not c then
while not c do
wait(0.3)
local c = b:FindFirstChild("Couch")
if c then humanoid.Jump = true humanoid:EquipTool(c) Break()  return end


humanoidrootpart.CFrame = CFrame.new(-86, 19, -129)



end


end

for i = 1, 5 do
wait(0.0001)

humanoidrootpart.CFrame = otherhumanoidrootpart.CFrame


end



otherhumanoid.Changed:Connect(function()
if otherhumanoid.Sit then

humanoidrootpart.CFrame = humanoidrootpart.CFrame + Vector3.new(0, 99999999, 0) 
wait(0.5)


c.Parent = player.Backpack

humanoidrootpart.CFrame = CFrame.new(-57, 2, -6)


return

end
end)

if c then
humanoid:EquipTool(c)


end

end)
 



end