--[[ 
ANTI-CHEAT • PRISON LIFE
Detecta comportamento de ESP e Aimbot
Server-side | Sem visual | Sem vantagem
--]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")

-- =========================
-- CONFIGURAÇÕES
-- =========================
local PREAIM_ANGLE = 5            -- graus
local PREAIM_TIME_LIMIT = 0.4     -- segundos
local SNAP_ANGLE = 40             -- graus
local ESP_FLAG_SCORE = 30
local AIMBOT_FLAG_SCORE = 40
local SUSPICIOUS_SCORE = 70

-- =========================
-- CACHE DE JOGADORES
-- =========================
local PlayerData = {}

local function getData(player)
	if not PlayerData[player] then
		PlayerData[player] = {
			lastLook = nil,
			lastUpdate = os.clock(),
			wallAimTime = 0,
			espScore = 0,
			aimbotScore = 0,
			flags = {}
		}
	end
	return PlayerData[player]
end

-- =========================
-- FUNÇÕES AUXILIARES
-- =========================
local rayParams = RaycastParams.new()
rayParams.FilterType = Enum.RaycastFilterType.Blacklist

local function hasWallBetween(fromPos, toPos, ignore)
	rayParams.FilterDescendantsInstances = ignore
	local result = Workspace:Raycast(fromPos, toPos - fromPos, rayParams)
	return result ~= nil
end

local function angleBetween(a, b)
	return math.deg(math.acos(math.clamp(a:Dot(b), -1, 1)))
end

-- =========================
-- DETECÇÃO DE ESP
-- =========================
local function analyzeESP(player, data)
	local char = player.Character
	if not char or not char:FindFirstChild("Head") then return end

	local head = char.Head
	local lookVector = head.CFrame.LookVector
	local camPos = head.Position

	for _, target in pairs(Players:GetPlayers()) do
		if target ~= player then
			local tChar = target.Character
			if tChar and tChar:FindFirstChild("Head") then
				local targetPos = tChar.Head.Position
				local dir = (targetPos - camPos)
				local angle = angleBetween(lookVector, dir.Unit)

				if angle < PREAIM_ANGLE then
					if hasWallBetween(camPos, targetPos, {char}) then
						data.wallAimTime += RunService.Heartbeat:Wait()
						if data.wallAimTime >= PREAIM_TIME_LIMIT then
							if not data.flags["PRE_AIM_WALL"] then
								data.espScore += ESP_FLAG_SCORE
								data.flags["PRE_AIM_WALL"] = true
							end
						end
					end
				end
			end
		end
	end
end

-- =========================
-- DETECÇÃO DE AIMBOT
-- =========================
local function analyzeAimbot(player, data)
	local char = player.Character
	if not char or not char:FindFirstChild("Head") then return end

	local currentLook = char.Head.CFrame.LookVector

	if data.lastLook then
		local delta = angleBetween(currentLook, data.lastLook)
		if delta >= SNAP_ANGLE then
			if not data.flags["AIM_SNAP"] then
				data.aimbotScore += AIMBOT_FLAG_SCORE
				data.flags["AIM_SNAP"] = true
			end
		end
	end

	data.lastLook = currentLook
end

-- =========================
-- LOOP PRINCIPAL
-- =========================
Players.PlayerAdded:Connect(function(player)
	getData(player)
end)

Players.PlayerRemoving:Connect(function(player)
	PlayerData[player] = nil
end)

RunService.Heartbeat:Connect(function()
	for _, player in pairs(Players:GetPlayers()) do
		local data = getData(player)

		if player.Character then
			analyzeESP(player, data)
			analyzeAimbot(player, data)

			if data.espScore >= SUSPICIOUS_SCORE 
			or data.aimbotScore >= SUSPICIOUS_SCORE then
				warn("[ANTI-CHEAT] Jogador suspeito:", player.Name)
				warn("ESP:", data.espScore, "AIMBOT:", data.aimbotScore)
				warn("Flags:", data.flags)
			end
		end
	end
end)
