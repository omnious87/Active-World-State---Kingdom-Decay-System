'''mermaid
flowchart TD
    %% Global Server Logic
    subgraph ServerCycle["Daily Server Reset Check"]
        SR["Server Reset Processing"] -->|Check Daily Kills| DC{"Kill Goal Met?"}
        DC -->|Yes| RNC["Reset Neglect Counter to 0"]
        DC -->|No| INC["Consecutive Neglect Counter +1"]
    end

    %% Dungeon & Field States
    subgraph DungeonField["Dungeon & Field Cascade"]
        INC --> NC{"Neglect Counter >= Threshold?"}
        NC -->|No| NormalDungeon["Dungeon: Normal State"]
        NC -->|"Yes (e.g., 7 Days)"| FullNeglect["Dungeon: Full Neglect"]

        FullNeglect -->|Immediate Spawn Table Change| OverflowField["Field: Overflow State"]
        OverflowField -->|Visual Indicator| Skybox1["Skybox Changes to Overflow"]
        OverflowField -->|Field Cull Threshold| EliteMonster["Spawn No-Loot / No-EXP Key Elite"]

        EliteMonster -->|Defeated| RecoverField["Field Recovered -> State: Normal"]
        
        OverflowField --> OF_Check{"Neglect >= Exhale Threshold?<br/>(e.g., 3 Days)"}
        OF_Check -->|Yes| PropagateField["Single Exhale: Propagate to Adjacent Fields"]
    end

    %% Settlement States
    subgraph SettlementCascade["Settlement System"]
        PropagateField -->|Adjacent Field Overflow| ChaosState["Settlement: Chaos State"]
        ChaosState --> ChaosEffects["- Panicked NPC Dialogues<br/>- Inflated Prices (300% / +200%)"]
        
        PropagateField -->|Direct Node Hit| CollapseState["Settlement: Collapse State"]
        CollapseState --> CollapseEffects["- De-spawn All NPCs & Infrastructure<br/>- Skybox Changes"]
    end

    %% Kingdom Level Event
    subgraph KingdomEvent["Kingdom Collapse Mechanic"]
        CollapseState --> KC_Check{"Infected Patch Area >= 50%?"}
        KC_Check -->|Yes| KingdomCollapse["Kingdom Collapse State"]
        
        KingdomCollapse --> SpeedUp["Propagation Speed: 3 Days -> 1 Day"]
        KingdomCollapse --> MassCascade["Domino Flip: Remaining Patch Area Collapses"]
        
        KingdomCollapse --> TugOfWar{"Recovered Area >= 50%?"}
        TugOfWar -->|Yes| GlobalReset["Global Patch Reset: All Nodes Normal, Counters Reset"]
    end

    %% Isolated Systems
    subgraph SpecialRules["Special Mechanics & Exclusions"]
        SafeHaven["Safe Haven: Guild HQ & Surrounding Fields"] -- "Immune to Overflow" --- TotalCollapse["Fallback Base on Kingdom Collapse"]
        
        NewContent["New Patch Dungeon Update"] --> FrozenCounter["Counter Frozen / NPCs Guard Entrance"]
        FrozenCounter --> HandoverCheck{"X Unique Players Reach F3?"}
        HandoverCheck -->|Yes| DeSpawnNPCs["NPCs De-spawn -> Decay Counter Activates"]
    end
'''
