# NEKATBOYS
Bisagaya
if not player:FindFirstChild("leaderstats") then
    local leaderstats = Instance.new("Folder", player)
    leaderstats.Name = "leaderstats"

    local fish = Instance.new("IntValue", leaderstats)
    fish.Name = "Fish"
    fish.Value = 0
end

local fishStat = player.leaderstats:FindFirstChild("Fish")
