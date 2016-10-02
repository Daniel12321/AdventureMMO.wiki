## Here you can find all the default configs for the plugin.

### config.conf:

    prefix="&7[&9MMO&7]"
    "recharge_millis"=200000

### blacklist.conf:

    blocked {
        "pixelmon:ThunderstoneAxe"=false
        "minecraft:wooden_axe"=false
    }

### moddedblocks.conf:

    "pixelmon:AmethystOre" {
        exp=250
        type=mining
    }
    "pixelmon:Bauxite" {
        exp=250
        type=mining
    }
    "pixelmon:CrystalOre" {
        exp=250
        type=mining
    }
    "pixelmon:DawnDuskstone_Ore" {
        exp=250
        type=mining
    }
    "pixelmon:Firestone_Ore" {
        exp=250
        type=mining
    }
    "pixelmon:Leafstone_Ore" {
        exp=250
        type=mining
    }
    "pixelmon:RubyOre" {
        exp=250
        type=mining
    }
    "pixelmon:SapphireOre" {
        exp=250
        type=mining
    }
    "pixelmon:SiliconOre" {
        exp=200
        type=mining
    }
    "pixelmon:Sun_Stone_Ore" {
        exp=250
        type=mining
    }
    "pixelmon:Thunderstone_Ore" {
        exp=250
        type=mining
    }
    "pixelmon:Waterstone_Ore" {
        exp=250
        type=mining
    }
NOTE: the default values included are the values for the pixelmon mod.  

### moddedtools.conf:

    "pixelmon:AmethystAxe" {
        type=axe
    }
    "pixelmon:AmethystHoe" {
        type=hoe
    }
    "pixelmon:AmethystPickaxe" {
        type=pickaxe
    }
    "pixelmon:AmethystShovel" {
        type=shovel
    }
    "pixelmon:CrystalAxe" {
        type=axe
    }
    "pixelmon:CrystalHoe" {
        type=hoe
    }
    "pixelmon:CrystalPickaxe" {
        type=pickaxe
    }
    "pixelmon:CrystalShovel" {
        type=shovel
    }
    "pixelmon:DawnstoneAxe" {
        type=axe
    }
    "pixelmon:DawnstoneHoe" {
        type=hoe
    }
    "pixelmon:DawnstonePickaxe" {
        type=pickaxe
    }
    "pixelmon:DawnstoneShovel" {
        type=shovel
    }
    "pixelmon:DuskstoneAxe" {
        type=axe
    }
    "pixelmon:DuskstoneHoe" {
        type=hoe
    }
    "pixelmon:DuskstonePickaxe" {
        type=pickaxe
    }
    "pixelmon:DuskstoneShovel" {
        type=shovel
    }
    "pixelmon:FirestoneAxe" {
        type=axe
    }
    "pixelmon:FirestoneHoe" {
        type=hoe
    }
    "pixelmon:FirestonePickaxe" {
        type=pickaxe
    }
    "pixelmon:FirestoneShovel" {
        type=shovel
    }
    "pixelmon:LeafstoneAxe" {
        type=axe
    }
    "pixelmon:LeafstoneHoe" {
        type=hoe
    }
    "pixelmon:LeafstonePickaxe" {
        type=pickaxe
    }
    "pixelmon:LeafstoneShovel" {
        type=shovel
    }
    "pixelmon:MoonstoneAxe" {
        type=axe
    }
    "pixelmon:MoonstoneHoe" {
        type=hoe
    }
    "pixelmon:MoonstonePickaxe" {
        type=pickaxe
    }
    "pixelmon:MoonstoneShovel" {
        type=shovel
    }
    "pixelmon:RubyAxe" {
        type=axe
    }
    "pixelmon:RubyHoe" {
        type=hoe
    }
    "pixelmon:RubyPickaxe" {
        type=pickaxe
    }
    "pixelmon:RubyShovel" {
        type=shovel
    }
    "pixelmon:SapphireAxe" {
        type=axe
    }
    "pixelmon:SapphireHoe" {
        type=hoe
    }
    "pixelmon:SapphirePickaxe" {
        type=pickaxe
    }
    "pixelmon:SapphireShovel" {
        type=shovel
    }
    "pixelmon:SunstoneAxe" {
        type=axe
    }
    "pixelmon:SunstoneHoe" {
        type=hoe
    }
    "pixelmon:SunstonePickaxe" {
        type=pickaxe
    }
    "pixelmon:SunstoneShovel" {
        type=shovel
    }
    "pixelmon:ThunderstoneAxe" {
        type=axe
    }
    "pixelmon:ThunderstoneHoe" {
        type=hoe
    }
    "pixelmon:ThunderstonePickaxe" {
        type=pickaxe
    }
    "pixelmon:ThunderstoneShovel" {
        type=shovel
    }
    "pixelmon:WaterstoneAxe" {
        type=axe
    }
    "pixelmon:WaterstoneHoe" {
        type=hoe
    }
    "pixelmon:WaterstonePickaxe" {
        type=pickaxe
    }
    "pixelmon:WaterstoneShovel" {
        type=shovel
    }
NOTE: the default values included are the values for the pixelmon mod.  

### advancedconfig.conf

    abilities {
        DODGE {
            beginvalue=0.0
            increment=0.1
        }
        "EXCAVATION_DOUBLEDROP" {
            beginvalue=0
            increment=0.2
        }
        "FARMING_DOUBLEDROP" {
            beginvalue=0.0
            increment=0.2
        }
        "GIGA_DRILL_BREAKER" {
            beginvalue=5.0
            increment=0.08
        }
        "GREEN_TERRA" {
            beginvalue=5.0
            increment=0.08
        }
        "MINING_DOUBLEDROP" {
            beginvalue=0.0
            increment=0.2
        }
        REPAIR {
            beginvalue=10
            increment=0.12
        }
        ROLL {
            beginvalue=0.0
            increment=0.2
        }
        SALVAGE {
            beginvalue=20.0
            increment=0.2
        }
        "SUMMON_HORSE" {
            beginvalue=2000.0
            # SUMMON_HORSE increment must have a negative value
            increment=-2.0
        }
        "SUMMON_OCELOT" {
            beginvalue=1500.0
            # SUMMON_OCELOT increment must have a negative value
            increment=-2.0
        }
        "SUMMON_WOLF" {
            beginvalue=1000.0
            # SUMMON_WOLF increment must have a negative value
            increment=-2.0
        }
        "SUPER_BREAKER" {
            beginvalue=5.0
            increment=0.08
        }
        "TREASURE_HUNT" {
            beginvalue=2.0
            increment=0.04
        }
        "TREE_VELLER" {
            beginvalue=5.0
            increment=0.08
        }
        "WATER_TREASURE" {
            beginvalue=99.0
            increment=0.2
        }
        "WOODCUTTING_DOUBLEDROP" {
            beginvalue=0.0
            increment=0.2
        }
    }
    # Here you can set the EXP you gain for each half-heart of fall damage
    acrobatics=4
    # Here you can set the EXP each block gives
    blocks {
        "BROWN_MUSHROOM"=35
        "BROWN_MUSHROOM_BLOCK"=15
        CACTUS=50
        CARROTS=50
        CLAY=40
        "COAL_ORE"=30
        "DIAMOND_ORE"=500
        DIRT=15
        "EMERALD_ORE"=550
        "GOLD_ORE"=250
        GRASS=30
        GRAVEL=20
        "IRON_ORE"=150
        "LAPIS_ORE"=50
        LEAVES=15
        LOG=50
        "MELON_BLOCK"=75
        "MOSSY_COBBLESTONE"=30
        MYCELIUM=40
        "NETHER_WART"=50
        OBSIDIAN=600
        POTATOES=50
        PUMPKIN=75
        "QUARTZ_ORE"=30
        "REDSTONE_ORE"=50
        "RED_MUSHROOM"=35
        "RED_MUSHROOM_BLOCK"=15
        REEDS=50
        SAND=15
        "SOUL_SAND"=40
        WATERLILY=35
        WHEAT=50
    }
    # Here you can set the EXP you gain for fishin one fish
    fishing=450
    # Here you can set the EXP you gain for taming one animal
    taming=750


