local Players = game:GetService("Players")
local RS = game:GetService("ReplicatedStorage")

local player = Players.LocalPlayer

local dec = RS.Remotes.Events.Economy:FindFirstChild("DecrementMoney")
local transfer = RS.Modules.Packages.Knit.Services.EconomyService.RE.Transfer

-- GUI
local gui = Instance.new("ScreenGui")
gui.Parent = player.PlayerGui
gui.ResetOnSpawn = false

local frame = Instance.new("Frame")
frame.Parent = gui
frame.Size = UDim2.new(0,320,0,230)
frame.Position = UDim2.new(0.5,-160,0.5,-115)
frame.BackgroundColor3 = Color3.fromRGB(35,35,35)
frame.Active = true
frame.Draggable = true

local title = Instance.new("TextLabel")
title.Parent = frame
title.Size = UDim2.new(1,0,0,30)
title.Text = "Painel de Dinheiro"
title.BackgroundTransparency = 1
title.TextColor3 = Color3.new(1,1,1)
title.TextScaled = true

-- caixa valor
local valorBox = Instance.new("TextBox")
valorBox.Parent = frame
valorBox.Size = UDim2.new(0.8,0,0,35)
valorBox.Position = UDim2.new(0.1,0,0.2,0)
valorBox.PlaceholderText = "Valor"
valorBox.TextScaled = true

-- botão dar para mim
local giveMe = Instance.new("TextButton")
giveMe.Parent = frame
giveMe.Size = UDim2.new(0.8,0,0,35)
giveMe.Position = UDim2.new(0.1,0,0.4,0)
giveMe.Text = "Dar para mim"
giveMe.TextScaled = true

-- botão tirar dinheiro do meu player
local takeMe = Instance.new("TextButton")
takeMe.Parent = frame
takeMe.Size = UDim2.new(0.8,0,0,35)
takeMe.Position = UDim2.new(0.1,0,0.55,0)
takeMe.Text = "Tirar do meu dinheiro"
takeMe.TextScaled = true

-- botão dar pro player mais próximo
local giveNearest = Instance.new("TextButton")
giveNearest.Parent = frame
giveNearest.Size = UDim2.new(0.8,0,0,35)
giveNearest.Position = UDim2.new(0.1,0,0.7,0)
giveNearest.Text = "Dar para jogador próximo"
giveNearest.TextScaled = true

-- função para achar player mais próximo
local function getNearestPlayer()
	local closest
	local shortest = math.huge

	local myChar = player.Character
	if not myChar then return end
	
	local myRoot = myChar:FindFirstChild("HumanoidRootPart")
	if not myRoot then return end

	for _,plr in pairs(Players:GetPlayers()) do
		if plr ~= player and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
			local dist = (plr.Character.HumanoidRootPart.Position - myRoot.Position).Magnitude
			if dist < shortest then
				shortest = dist
				closest = plr
			end
		end
	end

	return closest
end

-- dar dinheiro para si
giveMe.MouseButton1Click:Connect(function()
	local v = tonumber(valorBox.Text)
	if v and dec then
		dec:FireServer(-v)
	end
end)

-- tirar dinheiro do meu dinheiro
takeMe.MouseButton1Click:Connect(function()
	local v = tonumber(valorBox.Text)
	if v and dec then
		-- envia valor positivo para remover
		dec:FireServer(v)
	end
end)

-- dar dinheiro para o mais próximo
giveNearest.MouseButton1Click:Connect(function()
	local v = tonumber(valorBox.Text)
	local target = getNearestPlayer()
	if v and target and transfer then
		transfer:FireServer(target.Name, v)
	end
end)
