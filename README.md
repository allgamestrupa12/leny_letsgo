local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local SoundService = game:GetService("SoundService")

-- Funções radicais
local function virarMapa()
    for _, v in pairs(Workspace:GetDescendants()) do
        if v:IsA("BasePart") then
            v.Orientation = v.Orientation + Vector3.new(0, 0, 90)
        end
    end
end

local function removerColisao()
    for _, v in pairs(Workspace:GetDescendants()) do
        if v:IsA("BasePart") then
            v.CanCollide = false
        end
    end
end

local function explodirMapa()
    for _, v in pairs(Workspace:GetDescendants()) do
        if v:IsA("BasePart") then
            local explosion = Instance.new("Explosion")
            explosion.Position = v.Position
            explosion.BlastRadius = 15
            explosion.BlastPressure = 500000
            explosion.Parent = Workspace
        end
    end
end

local function floodObjetos()
    for i = 1, 100 do
        local part = Instance.new("Part")
        part.Size = Vector3.new(5,5,5)
        part.Position = Vector3.new(math.random(-100,100), 50, math.random(-100,100))
        part.Anchored = false
        part.BrickColor = BrickColor.Random()
        part.Parent = Workspace
    end
end

local function causarLag()
    for i = 1, 200 do
        local mesh = Instance.new("SpecialMesh", Instance.new("Part", Workspace))
        mesh.MeshType = Enum.MeshType.Sphere
        mesh.Parent.Size = Vector3.new(2,2,2)
        mesh.Parent.Position = Vector3.new(math.random(-200,200), 60, math.random(-200,200))
        mesh.Parent.Anchored = false
        mesh.Parent.CanCollide = false
        mesh.Parent.BrickColor = BrickColor.new("Really red")
    end
end

local function mudarVisualMapa()
    for _, v in pairs(Workspace:GetDescendants()) do
        if v:IsA("BasePart") then
            v.BrickColor = BrickColor.new("Really red")
            v.Material = Enum.Material.Neon
        end
    end
end

local function tocarMusicaMexicana()
    local sound = Instance.new("Sound")
    sound.SoundId = "rbxassetid://1842164142" -- Música mexicana (exemplo)
    sound.Volume = 3
    sound.Looped = true
    sound.Parent = SoundService
    sound:Play()
end

-- Painel Hack UI
local function criarPainel(jogador)
    local playerGui = jogador:WaitForChild("PlayerGui")
    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "LetsGuiHackPainel"
    screenGui.Parent = playerGui

    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(0, 400, 0, 450)
    frame.Position = UDim2.new(0.5, -200, 0.5, -225)
    frame.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
    frame.BorderSizePixel = 5
    frame.Parent = screenGui

    local titulo = Instance.new("TextLabel")
    titulo.Text = "Lets Gui Hack"
    titulo.Size = UDim2.new(1, 0, 0, 50)
    titulo.Position = UDim2.new(0, 0, 0, 0)
    titulo.Font = Enum.Font.FredokaOne
    titulo.TextSize = 32
    titulo.TextColor3 = Color3.fromRGB(255,255,255)
    titulo.BackgroundTransparency = 1
    titulo.Parent = frame

    local opcoes = {
        {"Virar Mapa", virarMapa},
        {"Remover Colisão", removerColisao},
        {"Explodir Mapa", explodirMapa},
        {"Flood de Objetos", floodObjetos},
        {"Lag", causarLag},
        {"Visual Vermelho", mudarVisualMapa},
        {"Música Mexicana", tocarMusicaMexicana}
    }

    for i, opcao in ipairs(opcoes) do
        local botao = Instance.new("TextButton")
        botao.Size = UDim2.new(1, -40, 0, 45)
        botao.Position = UDim2.new(0, 20, 0, 50 + (i - 1)*55)
        botao.Font = Enum.Font.FredokaOne
        botao.TextSize = 24
        botao.TextColor3 = Color3.fromRGB(255,255,255)
        botao.BackgroundColor3 = Color3.fromRGB(150, 0, 0)
        botao.Text = opcao[1]
        botao.Parent = frame
        botao.MouseButton1Click:Connect(function()
            opcao[2]()
        end)
    end
end

-- Inicialização automática para todos jogadores
Players.PlayerAdded:Connect(function(player)
    player.CharacterAdded:Connect(function()
        criarPainel(player)
    end)
end)

for _, player in pairs(Players:GetPlayers()) do
    criarPainel(player)
end
