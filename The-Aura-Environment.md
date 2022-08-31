function()
    aura_env.rtbcount = 0
    
    aura_env.rtb1 = UnitBuff("player", "Shark Infested Waters")
    aura_env.rtb2 = UnitBuff("player", "True Bearing")
    aura_env.rtb3 = UnitBuff("player", "Grand Melee")
    aura_env.rtb4 = UnitBuff("player", "Jolly Roger")
    aura_env.rtb5 = UnitBuff("player", "Broadsides")
    aura_env.rtb6 = UnitBuff("player", "Buried Treasure")
    
    if aura_env.rtb1 then
        aura_env.rtbcount =  aura_env.rtbcount + 1
    end
    if aura_env.rtb2 then
        aura_env.rtbcount =  aura_env.rtbcount + 1
    end