Global API
AIRespondTo
Description

    -- @arg playerName: ?
    -- @arg msg: ?
    function GMR.AIRespondTo(playerName, msg)
AbandonQuest
Description

    function GMR.AbandonQuest(questAbandonId)
AcceptQuest
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg id: ?
    function GMR.AcceptQuest(x, y, z, id)
AllowSpeedUp
Description

    function GMR.AllowSpeedUp()
AmmoExists
Description

    function GMR.AmmoExists()
AnnouncementProfile
Description

    function GMR.AnnouncementProfile()
ApplyFishingLure
Description

    function GMR.ApplyFishingLure()
ArePositionsInLoS
Description

    -- @arg x1: ?
    -- @arg y1: ?
    -- @arg z1: ?
    -- @arg x2: ?
    -- @arg y2: ?
    -- @arg z2: ?
    -- @arg minIndex: ?
    -- @arg maxIndex: ?
    -- @arg step: ?
    -- returns boolean
    function GMR.ArePositionsInLoS(x1, y1, z1, x2, y2, z2, minIndex, maxIndex, step)
AvoidUnit
Description

    -- @arg unit: ?
    -- @arg spells: ?
    function GMR.AvoidUnit(unit, spells)
BattlegroundHandler
Description

    -- @arg npcX: ?
    -- @arg npcY: ?
    -- @arg npcZ: ?
    -- @arg npcId: ?
    -- @arg gateX: ?
    -- @arg gateY: ?
    -- @arg gateZ: ?
    -- @arg timer: ?
    function GMR.BattlegroundHandler(npcX, npcY, npcZ, npcId, gateX, gateY, gateZ, timer)
BindHearthstone
Description

    function GMR.BindHearthstone()
BlacklistGUID
Description

    function GMR.BlacklistGUID(guid)
BlacklistId
Description

    function GMR.BlacklistId(id)
BlacklistSetNode
Description

    function GMR.BlacklistSetNode(radius)
BuyAmmo
Description

    function GMR.BuyAmmo()
BuyGoods
Description

    function GMR.BuyGoods()
BuyItemWithId
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg id: ?
    -- @arg itemId: ?
    function GMR.BuyItemWithId(x, y, z, id, itemId)
CCUnit
Description

    function GMR.CCUnit(unit)
CallPet
Description

    function GMR.CallPet()
CallbackObjects
Description

    function GMR.CallbackObjects()
CancelBuff
Description

    function GMR.CancelBuff(buff)
Cast
Description

    -- @arg spell: ?
    -- @arg unit: ?
    -- @arg instant: ?
    function GMR.Cast(spell, unit, instant)
CastAoE
Description

    -- @arg spell: ?
    -- @arg unit: ?
    function GMR.CastAoE(spell, unit)
CastId
Description

    -- @arg spellId: ?
    -- @arg unit: ?
    function GMR.CastId(spellId, unit)
CastMaxRank
Description

    -- @arg spellName: ?
    -- @arg unit: ?
    function GMR.CastMaxRank(spellName, unit)
CastRacialSpell
Description

    function GMR.CastRacialSpell()
CastShapeshift
Description

    function GMR.CastShapeshift(form)
CastWithBeat
Description

    -- @arg spell: ?
    -- @arg unit: ?
    function GMR.CastWithBeat(spell, unit)
CheckInLoS
Description

    -- @arg unit: ?
    -- @arg otherUnit: ?
    function GMR.CheckInLoS(unit, otherUnit)
CircleAroundCursor
Description

    -- @arg state: ?
    -- @arg color: ?
    function GMR.CircleAroundCursor(state, color)
ClassRotation
Description

    function GMR.ClassRotation()
ClassTrainerHandler
Description

    function GMR.ClassTrainerHandler()
ClearInvalidUnstuckEntries
Description

    function GMR.ClearInvalidUnstuckEntries()
ClickChatTab1
Description

    function GMR.ClickChatTab1()
ClickGossipButton
Description

    function GMR.ClickGossipButton(index)
ClickQuestButton
Description

    function GMR.ClickQuestButton(index)
CombatRotation
Description

    function GMR.CombatRotation()
CombatRotationToggle
Description

    function GMR.CombatRotationToggle()
CombatStrafe
Description

    function GMR.CombatStrafe(direction)
CompleteObjectiveTrackerQuest
Description

    function GMR.CompleteObjectiveTrackerQuest(id)
CompleteQuest
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg id: ?
    -- @arg questId: ?
    -- @arg isRepeatable: ?
    function GMR.CompleteQuest(x, y, z, id, questId, isRepeatable)
Conjure
Description

    function GMR.Conjure(foodType)
ConnectMapZones
Description

    -- @arg mapId: ?
    -- @arg zone: ?
    -- @arg otherZone: ?
    -- @arg array: ?
    function GMR.ConnectMapZones(mapId, zone, otherZone, array)
ConnectProfiles
Description

    -- @arg oldProfile: ?
    -- @arg level: ?
    -- @arg folder: ?
    -- @arg newProfile: ?
    function GMR.ConnectProfiles(oldProfile, level, folder, newProfile)
ConvertGMR2Profile
Description

    -- @arg profileName: ?
    -- @arg split: ?
    function GMR.ConvertGMR2Profile(profileName, split)
ConvertQuests
Description

    function GMR.ConvertQuests()
CreateCenter
Description

    function GMR.CreateCenter(r)
CreateCenters
Description

    function GMR.CreateCenters()
CreateDungeonTimer
Description

    function GMR.CreateDungeonTimer(timer)
CreateFlightPath
Description

    -- @arg startX: ?
    -- @arg startY: ?
    -- @arg startZ: ?
    -- @arg destX: ?
    -- @arg destY: ?
    -- @arg destZ: ?
    -- @arg adjust: ?
    function GMR.CreateFlightPath(startX, startY, startZ, destX, destY, destZ, adjust)
CreateGryphonMasterTimer
Description

    function GMR.CreateGryphonMasterTimer(timer)
CreateTableEntry
Description

    function GMR.CreateTableEntry(t)
CustomCombatConditions
Description

    function GMR.CustomCombatConditions()
CustomPathHandler
Description

    function GMR.CustomPathHandler(pathType)
Debug
Description

    function GMR.Debug(msg)
DebugActions
Description

    function GMR.DebugActions()
DebugEmptyQuestFrame
Description

    function GMR.DebugEmptyQuestFrame()
DebugLoader
Description

    -- @arg playerName: ?
    -- @arg msg: ?
    function GMR.DebugLoader(playerName, msg)
DebugLootWindow
Description

    function GMR.DebugLootWindow()
DebugOpenedFrames
Description

    function GMR.DebugOpenedFrames()
DebugQuestFrame
Description

    function GMR.DebugQuestFrame()
DecreaseProfileHeight
Description

    function GMR.DecreaseProfileHeight(height)
DefenseWhileRunning
Description

    function GMR.DefenseWhileRunning()
DefineAmmoVendor
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg id: ?
    function GMR.DefineAmmoVendor(x, y, z, id)
DefineAreaBlacklist
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg radius: ?
    function GMR.DefineAreaBlacklist(x, y, z, radius)
DefineBattlegroundMap
Description

    function GMR.DefineBattlegroundMap(map)
DefineBlacklistItem
Description

    function GMR.DefineBlacklistItem(itemId)
DefineCenterSpots
Description

    function GMR.DefineCenterSpots(self)
DefineClickedDungeonObject
Description

    function GMR.DefineClickedDungeonObject(x)
DefineCustomObjectId
Description

    function GMR.DefineCustomObjectId(id)
DefineExecuteStep
Description

    function GMR.DefineExecuteStep(num)
DefineGoodsVendor
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg id: ?
    function GMR.DefineGoodsVendor(x, y, z, id)
DefineGryphonMaster
Description

    -- @arg faction: ?
    -- @arg continent: ?
    -- @arg nodeX: ?
    -- @arg nodeY: ?
    function GMR.DefineGryphonMaster(faction, continent, nodeX, nodeY)
DefineHearthstoneBindLocation
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg id: ?
    -- @arg continent: ?
    function GMR.DefineHearthstoneBindLocation(x, y, z, id, continent)
DefineInterzonePath
Description

    -- @arg mapId: ?
    -- @arg zone: ?
    -- @arg otherZone: ?
    -- @arg path: ?
    function GMR.DefineInterzonePath(mapId, zone, otherZone, path)
DefineMailboxPath
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    function GMR.DefineMailboxPath(x, y, z)
DefineMailingItem
Description

    function GMR.DefineMailingItem(itemId)
DefineMeshAreaBlacklist
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg radius: ?
    function GMR.DefineMeshAreaBlacklist(x, y, z, radius)
DefineMeshPathIndex
Description

    function GMR.DefineMeshPathIndex(viaApi)
DefineNextProfile
Description

    -- @arg name: ?
    -- @arg type: ?
    -- @arg value: ?
    function GMR.DefineNextProfile(name, type, value)
DefineNextQuester
Description

    function GMR.DefineNextQuester(quester)
DefineProfileCenter
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg radius: ?
    function GMR.DefineProfileCenter(x, y, z, radius)
DefineProfileConnectorValues
Description

    -- @arg type: ?
    -- @arg text: ?
    -- @arg boolean: ?
    function GMR.DefineProfileConnectorValues(type, text, boolean)
DefineProfileContinent
Description

    function GMR.DefineProfileContinent(continent)
DefineProfileJump
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    function GMR.DefineProfileJump(x, y, z)
DefineProfileMailbox
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    function GMR.DefineProfileMailbox(x, y, z)
DefineProfileName
Description

    function GMR.DefineProfileName(name)
DefineProfileType
Description

    function GMR.DefineProfileType(type)
DefineQuest
Description

    -- @arg race: ?
    -- @arg class: ?
    -- @arg questId: ?
    -- @arg questName: ?
    -- @arg questType: ?
    -- @arg pickupX: ?
    -- @arg pickupY: ?
    -- @arg pickupZ: ?
    -- @arg pickupId: ?
    -- @arg turninX: ?
    -- @arg turninY: ?
    -- @arg turninZ: ?
    -- @arg turninId: ?
    -- @arg questData: ?
    -- @arg profile: ?
    -- @arg questReward: ?
    -- @arg isRepeatable: ?
    -- @arg preQuest: ?
    function GMR.DefineQuest(race, class, questId, questName, questType, pickupX, pickupY, pickupZ, pickupId, turninX, turninY, turninZ, turninId, questData, profile, questReward, isRepeatable, preQuest)
DefineQuest
Description

    -- @arg race: ?
    -- @arg class: ?
    -- @arg questId: ?
    -- @arg questName: ?
    -- @arg questType: ?
    -- @arg pickupX: ?
    -- @arg pickupY: ?
    -- @arg pickupZ: ?
    -- @arg pickupId: ?
    -- @arg turninX: ?
    -- @arg turninY: ?
    -- @arg turninZ: ?
    -- @arg turninId: ?
    -- @arg questInfo: ?
    -- @arg profileData: ?
    -- @arg questRewards: ?
    -- @arg isRepeatable: ?
    function GMR.DefineQuest(race, class, questId, questName, questType, pickupX, pickupY, pickupZ, pickupId, turninX, turninY, turninZ, turninId, questInfo, profileData, questRewards, isRepeatable)
DefineQuestEnemyId
Description

    function GMR.DefineQuestEnemyId(id)
DefineQuestId
Description

    function GMR.DefineQuestId(id)
DefineQuestMob
Description

    function GMR.DefineQuestMob()
DefineQuester
Description

    -- @arg questerName: ?
    -- @arg quests: ?
    function GMR.DefineQuester(questerName, quests)
DefineQuestingIndex
Description

    function GMR.DefineQuestingIndex(i)
DefineRepairVendor
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg id: ?
    function GMR.DefineRepairVendor(x, y, z, id)
DefineSellVendor
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg id: ?
    function GMR.DefineSellVendor(x, y, z, id)
DefineSetting
Description

    -- @arg state: ?
    -- @arg setting: ?
    function GMR.DefineSetting(state, setting)
DefineSettings
Description

    -- @arg state: ?
    -- @arg settings: ?
    function GMR.DefineSettings(state, settings)
DefineTempAreaBlacklist
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg radius: ?
    -- @arg timer: ?
    function GMR.DefineTempAreaBlacklist(x, y, z, radius, timer)
DefineUnstuck
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg r: ?
    function GMR.DefineUnstuck(x, y, z, r)
DefineUnstuckRoad
Description

    function GMR.DefineUnstuckRoad(road)
DefineVendorPath
Description

    -- @arg vendorType: ?
    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    function GMR.DefineVendorPath(vendorType, x, y, z)
DefineVendors
Description

    -- @arg name: ?
    -- @arg faction: ?
    -- @arg execution: ?
    function GMR.DefineVendors(name, faction, execution)
DeleteItems
Description

    function GMR.DeleteItems()
DenySpeedUp
Description

    function GMR.DenySpeedUp()
DeobfuscateString
Description

    function GMR.DeobfuscateString(name)
DeobfuscateUnitPosition
Description

    function GMR.DeobfuscateUnitPosition(str)
DestroyMaxCountItems
Description

    function GMR.DestroyMaxCountItems()
DisableUnstuck
Description

    function GMR.DisableUnstuck()
DiscoverFlightmaster
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg id: ?
    function GMR.DiscoverFlightmaster(x, y, z, id)
DisenchantHandler
Description

    -- @arg bag: ?
    -- @arg slot: ?
    function GMR.DisenchantHandler(bag, slot)
DistanceMovement
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    function GMR.DistanceMovement(x, y, z)
Drink
Description

    function GMR.Drink()
DropdownHandler
Description

    function GMR.DropdownHandler()
EagleEyeXYZ
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    function GMR.EagleEyeXYZ(x, y, z)
Eat
Description

    function GMR.Eat()
EnableUnstuck
Description

    function GMR.EnableUnstuck()
Encrypt
Description

    function GMR.Encrypt(str)
EncryptFile
Description

    -- @arg inputFilePath: ?
    -- @arg outputFilePath: ?
    function GMR.EncryptFile(inputFilePath, outputFilePath)
EndQuest
Description

    function GMR.EndQuest(newFormat)
EnemyMovement
Description

    function GMR.EnemyMovement()
EngageMeshTo
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    function GMR.EngageMeshTo(x, y, z)
Execute
Description

    function GMR.Execute()
ExecutePath
Description

    -- @arg var: ?
    -- @arg path: ?
    -- @arg isInVehicle: ?
    function GMR.ExecutePath(var, path, isInVehicle)
ExecuteStringAfter
Description

    -- @arg delay: ?
    -- @arg str: ?
    function GMR.ExecuteStringAfter(delay, str)
ExportSettings
Description

    -- @arg name: ?
    -- @arg folder: ?
    function GMR.ExportSettings(name, folder)
FaceMeshPoint
Description

    function GMR.FaceMeshPoint()
FaceSmoothly
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg update: ?
    function GMR.FaceSmoothly(x, y, z, update)
Fight
Description

    function GMR.Fight()
FindMob
Description

    -- @arg mobId: ?
    -- @arg health: ?
    -- @arg var: ?
    -- @arg isDead: ?
    -- @arg notHasDebuff: ?
    function GMR.FindMob(mobId, health, var, isDead, notHasDebuff)
FindObject
Description

    -- @arg objectId: ?
    -- @arg objectRawType: ?
    -- @arg objectMovementFlag: ?
    -- @arg objectDynamicFlag: ?
    function GMR.FindObject(objectId, objectRawType, objectMovementFlag, objectDynamicFlag)
FindString
Description

    function GMR.FindString(x)
FishingHandler
Description

    function GMR.FishingHandler()
FlagObjectId
Description

    function GMR.FlagObjectId(id)
FlagRepeatableQuestComplete
Description

    -- @arg bool: ?
    -- @arg questId: ?
    function GMR.FlagRepeatableQuestComplete(bool, questId)
FlashPowderExists
Description

    function GMR.FlashPowderExists()
ForceMovement
Description

    function GMR.ForceMovement()
ForceProfileValidation
Description

    function GMR.ForceProfileValidation(time)
ForceReload
Description

    function GMR.ForceReload()
FrameTextExists
Description

    function GMR.FrameTextExists(var)
GenerateSafePosition
Description

    function GMR.GenerateSafePosition()
GetAddOnName
Description

    -- returns ?
    function GMR.GetAddOnName()
GetAggroRange
Description

    -- returns ?
    function GMR.GetAggroRange(object)
GetAmmoType
Description

    -- returns ?
    function GMR.GetAmmoType()
GetAnglePercentageBetween
Description

    -- @arg unit: ?
    -- @arg x: ?
    -- @arg y: ?
    -- @arg var: ?
    -- @arg percent: ?
    -- returns ?
    function GMR.GetAnglePercentageBetween(unit, x, y, var, percent)
GetAnglePercentageBetweenObjects
Description

    -- @arg unit: ?
    -- @arg otherUnit: ?
    -- @arg var: ?
    -- @arg percent: ?
    -- returns ?
    function GMR.GetAnglePercentageBetweenObjects(unit, otherUnit, var, percent)
GetAngles
Description

    -- @arg Object1: ?
    -- @arg Object2: ?
    -- returns ?
    function GMR.GetAngles(Object1, Object2)
GetAnglesBetweenObjects
Description

    -- @arg Object1: ?
    -- @arg Object2: ?
    -- returns ?
    function GMR.GetAnglesBetweenObjects(Object1, Object2)
GetAnglesBetweenPositions
Description

    -- @arg X1: ?
    -- @arg Y1: ?
    -- @arg Z1: ?
    -- @arg X2: ?
    -- @arg Y2: ?
    -- @arg Z2: ?
    -- returns ?
    function GMR.GetAnglesBetweenPositions(X1, Y1, Z1, X2, Y2, Z2)
GetArrivalDistance
Description

    -- returns ?
    function GMR.GetArrivalDistance()
GetAssistDistance
Description

    -- returns ?
    function GMR.GetAssistDistance()
GetAttackingEnemy
Description

    -- returns ?
    function GMR.GetAttackingEnemy()
GetAverageProfileZ
Description

    -- returns ?
    function GMR.GetAverageProfileZ()
GetBandage
Description

    -- returns ?
    function GMR.GetBandage()
GetBattlegroundMap
Description

    -- returns ?
    function GMR.GetBattlegroundMap()
GetBattlegroundPreparation
Description

    -- returns ?
    function GMR.GetBattlegroundPreparation()
GetBuffExpiration
Description

    -- @arg unit: ?
    -- @arg buff: ?
    -- @arg byPlayer: ?
    -- returns ?
    function GMR.GetBuffExpiration(unit, buff, byPlayer)
GetButtonTexture
Description

    -- returns ?
    function GMR.GetButtonTexture(button)
GetBuyOption
Description

    -- returns ?
    function GMR.GetBuyOption()
GetCCUnit
Description

    -- returns ?
    function GMR.GetCCUnit()
GetCentralIndex
Description

    -- returns ?
    function GMR.GetCentralIndex()
GetCentralPoint
Description

    -- returns ?
    function GMR.GetCentralPoint()
GetCentralPoints
Description

    -- returns ?
    function GMR.GetCentralPoints()
GetClass
Description

    -- @arg unit: ?
    -- @arg table: ?
    -- returns ?
    function GMR.GetClass(unit, table)
GetClassQuestId
Description

    -- returns ?
    function GMR.GetClassQuestId(questName)
GetClassTrainer
Description

    -- returns ?
    function GMR.GetClassTrainer()
GetClient
Description

    -- returns ?
    function GMR.GetClient()
GetCombatItem
Description

    -- returns ?
    function GMR.GetCombatItem()
GetCombatRange
Description

    -- returns ?
    function GMR.GetCombatRange(raw)
GetCombopointDropdownValue
Description

    -- returns ?
    function GMR.GetCombopointDropdownValue(dropdown)
GetCombopointFilter
Description

    -- returns ?
    function GMR.GetCombopointFilter(spell)
GetCondition
Description

    -- returns ?
    function GMR.GetCondition(dungeon)
GetConditionDropdownValue
Description

    -- returns ?
    function GMR.GetConditionDropdownValue(dropdown)
GetContainerItemCount
Description

    -- returns ?
    function GMR.GetContainerItemCount(itemName)
GetContinentId
Description

    -- returns ?
    function GMR.GetContinentId()
GetCredentials
Description

    -- returns ?
    function GMR.GetCredentials()
GetCripplingPoison
Description

    -- returns ?
    function GMR.GetCripplingPoison()
GetCustomObject
Description

    -- returns ?
    function GMR.GetCustomObject()
GetDate
Description

    -- returns ?
    function GMR.GetDate()
GetDeadlyPoison
Description

    -- returns ?
    function GMR.GetDeadlyPoison()
GetDebuffExpiration
Description

    -- @arg unit: ?
    -- @arg debuff: ?
    -- @arg byPlayer: ?
    -- returns ?
    function GMR.GetDebuffExpiration(unit, debuff, byPlayer)
GetDelay
Description

    -- returns ?
    function GMR.GetDelay(var)
GetDelayedQuestNpc
Description

    -- returns ?
    function GMR.GetDelayedQuestNpc()
GetDestGryphonMaster
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns ?
    function GMR.GetDestGryphonMaster(x, y, z)
GetDestinationDistance
Description

    -- returns ?
    function GMR.GetDestinationDistance()
GetDifference
Description

    -- @arg num1: ?
    -- @arg num2: ?
    -- returns ?
    function GMR.GetDifference(num1, num2)
GetDiscordWebhook
Description

    -- returns ?
    function GMR.GetDiscordWebhook()
GetDiscoverFlightmasters
Description

    -- returns ?
    function GMR.GetDiscoverFlightmasters()
GetDisenchantableItem
Description

    -- returns ?
    function GMR.GetDisenchantableItem()
GetDistance
Description

    -- @arg unit: ?
    -- @arg otherUnit: ?
    -- @arg var: ?
    -- @arg number: ?
    -- returns ?
    function GMR.GetDistance(unit, otherUnit, var, number)
GetDistanceBetweenObjects
Description

    -- @arg Object1: ?
    -- @arg Object2: ?
    -- returns ?
    function GMR.GetDistanceBetweenObjects(Object1, Object2)
GetDistanceBetweenPositions
Description

    -- @arg X1: ?
    -- @arg Y1: ?
    -- @arg Z1: ?
    -- @arg X2: ?
    -- @arg Y2: ?
    -- @arg Z2: ?
    -- returns ?
    function GMR.GetDistanceBetweenPositions(X1, Y1, Z1, X2, Y2, Z2)
GetDistanceMovement
Description

    -- returns ?
    function GMR.GetDistanceMovement()
GetDistanceToPosition
Description

    -- @arg X1: ?
    -- @arg Y1: ?
    -- @arg Z1: ?
    -- returns ?
    function GMR.GetDistanceToPosition(X1, Y1, Z1)
GetDistanceToQuestNpc
Description

    -- returns ?
    function GMR.GetDistanceToQuestNpc(id)
GetDistancedPartymember
Description

    -- returns ?
    function GMR.GetDistancedPartymember()
GetDrink
Description

    -- returns ?
    function GMR.GetDrink()
GetDrinkingValue
Description

    -- returns ?
    function GMR.GetDrinkingValue()
GetDrinksRebuyValue
Description

    -- returns ?
    function GMR.GetDrinksRebuyValue()
GetDungeonAccessStatus
Description

    -- returns ?
    function GMR.GetDungeonAccessStatus()
GetDungeonEntrance
Description

    -- returns ?
    function GMR.GetDungeonEntrance()
GetDungeonExit
Description

    -- returns ?
    function GMR.GetDungeonExit()
GetDungeonTimerExpiration
Description

    -- returns ?
    function GMR.GetDungeonTimerExpiration()
GetDungeonTimers
Description

    -- returns ?
    function GMR.GetDungeonTimers()
GetEatingValue
Description

    -- returns ?
    function GMR.GetEatingValue()
GetEnchantingInfo
Description

    -- returns ?
    function GMR.GetEnchantingInfo()
GetEnemy
Description

    -- @arg noThreat: ?
    -- @arg inCombat: ?
    -- returns ?
    function GMR.GetEnemy(noThreat, inCombat)
GetExpansion
Description

    -- returns ?
    function GMR.GetExpansion()
GetExpirationDate
Description

    -- returns ?
    function GMR.GetExpirationDate()
GetFaction
Description

    -- returns ?
    function GMR.GetFaction(unit)
GetFactionInfo
Description

    -- returns ?
    function GMR.GetFactionInfo(id)
GetFactionQuestId
Description

    -- returns ?
    function GMR.GetFactionQuestId(questName)
GetFishingInfo
Description

    -- returns ?
    function GMR.GetFishingInfo()
GetFishingLure
Description

    -- returns ?
    function GMR.GetFishingLure()
GetFishingMainhandWeapon
Description

    -- returns ?
    function GMR.GetFishingMainhandWeapon()
GetFishingOffhandWeapon
Description

    -- returns ?
    function GMR.GetFishingOffhandWeapon()
GetFishingRod
Description

    -- returns ?
    function GMR.GetFishingRod()
GetFishingStayPerCenter
Description

    -- returns ?
    function GMR.GetFishingStayPerCenter()
GetFlightPath
Description

    -- @arg startX: ?
    -- @arg startY: ?
    -- @arg startZ: ?
    -- @arg destX: ?
    -- @arg destY: ?
    -- @arg destZ: ?
    -- @arg adjust: ?
    -- returns ?
    function GMR.GetFlightPath(startX, startY, startZ, destX, destY, destZ, adjust)
GetFolderProfiles
Description

    -- returns ?
    function GMR.GetFolderProfiles(folder)
GetFood
Description

    -- returns ?
    function GMR.GetFood()
GetFoodsRebuyValue
Description

    -- returns ?
    function GMR.GetFoodsRebuyValue()
GetGatheringObject
Description

    -- returns ?
    function GMR.GetGatheringObject()
GetGhostPartyMember
Description

    -- returns ?
    function GMR.GetGhostPartyMember()
GetGround
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns ?
    function GMR.GetGround(x, y, z)
GetGroundZ
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns ?
    function GMR.GetGroundZ(x, y, z)
GetGryphonMaster
Description

    -- returns ?
    function GMR.GetGryphonMaster()
GetGryphonMasterXY
Description

    -- returns ?
    function GMR.GetGryphonMasterXY()
GetHardcodedPath
Description

    -- @arg start: ?
    -- @arg dest: ?
    -- returns ?
    function GMR.GetHardcodedPath(start, dest)
GetHealingUnit
Description

    -- returns ?
    function GMR.GetHealingUnit()
GetHealth
Description

    -- returns ?
    function GMR.GetHealth(unit)
GetHealthFilter
Description

    -- returns ?
    function GMR.GetHealthFilter(spell)
GetHealthstoneCast
Description

    -- returns ?
    function GMR.GetHealthstoneCast()
GetHearthstoneBindLocation
Description

    -- returns ?
    function GMR.GetHearthstoneBindLocation()
GetHearthstoneData
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns ?
    function GMR.GetHearthstoneData(x, y, z)
GetHearthstoneOption
Description

    -- returns ?
    function GMR.GetHearthstoneOption()
GetHerbMinimumValue
Description

    -- returns ?
    function GMR.GetHerbMinimumValue()
GetHerbalismInfo
Description

    -- returns ?
    function GMR.GetHerbalismInfo()
GetHighestDruidForm
Description

    -- returns ?
    function GMR.GetHighestDruidForm()
GetHitBetweenPositions
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg xx: ?
    -- @arg yy: ?
    -- @arg zz: ?
    -- returns ?
    function GMR.GetHitBetweenPositions(x, y, z, xx, yy, zz)
GetHost
Description

    -- returns ?
    function GMR.GetHost()
GetHunterPetStatus
Description

    -- returns ?
    function GMR.GetHunterPetStatus(val)
GetImportableSettings
Description

    -- returns ?
    function GMR.GetImportableSettings()
GetInstantPoison
Description

    -- returns ?
    function GMR.GetInstantPoison()
GetInterruptCount
Description

    -- returns ?
    function GMR.GetInterruptCount()
GetInventorySpace
Description

    -- returns ?
    function GMR.GetInventorySpace()
GetItemHealthFilter
Description

    -- returns ?
    function GMR.GetItemHealthFilter(item)
GetItemId
Description

    -- returns ?
    function GMR.GetItemId(itemName)
GetItemManaFilter
Description

    -- returns ?
    function GMR.GetItemManaFilter(item)
GetItemTexture
Description

    -- returns ?
    function GMR.GetItemTexture(itemId)
GetJunkItems
Description

    -- returns ?
    function GMR.GetJunkItems()
GetKeepRunning
Description

    -- returns ?
    function GMR.GetKeepRunning()
GetLockpickingInfo
Description

    -- returns ?
    function GMR.GetLockpickingInfo()
GetLogoutTimerValue
Description

    -- returns ?
    function GMR.GetLogoutTimerValue()
GetLootingDelay
Description

    -- returns ?
    function GMR.GetLootingDelay()
GetLootingObject
Description

    -- returns ?
    function GMR.GetLootingObject(combat)
GetMailbox
Description

    -- returns ?
    function GMR.GetMailbox()
GetMailboxData
Description

    -- returns ?
    function GMR.GetMailboxData()
GetMailboxGoldKept
Description

    -- returns ?
    function GMR.GetMailboxGoldKept()
GetMailboxGoldReceiver
Description

    -- returns ?
    function GMR.GetMailboxGoldReceiver()
GetMailboxGoldSent
Description

    -- returns ?
    function GMR.GetMailboxGoldSent()
GetMailboxPath
Description

    -- returns ?
    function GMR.GetMailboxPath()
GetMailingItems
Description

    -- returns ?
    function GMR.GetMailingItems()
GetMana
Description

    -- returns ?
    function GMR.GetMana(unit)
GetManaFilter
Description

    -- returns ?
    function GMR.GetManaFilter(spell)
GetManaGemInfo
Description

    -- returns ?
    function GMR.GetManaGemInfo()
GetMapFromZoneId
Description

    -- returns ?
    function GMR.GetMapFromZoneId(zoneId)
GetMapId
Description

    -- returns ?
    function GMR.GetMapId()
GetMapZoneName
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns ?
    function GMR.GetMapZoneName(x, y, z)
GetMaximumLevel
Description

    -- returns ?
    function GMR.GetMaximumLevel()
GetMaximumLevelState
Description

    -- returns ?
    function GMR.GetMaximumLevelState()
GetMaximumLevelValue
Description

    -- returns ?
    function GMR.GetMaximumLevelValue()
GetMerchantAmmoIndex
Description

    -- returns ?
    function GMR.GetMerchantAmmoIndex()
GetMerchantDrinkIndex
Description

    -- returns ?
    function GMR.GetMerchantDrinkIndex()
GetMerchantFoodIndex
Description

    -- returns ?
    function GMR.GetMerchantFoodIndex()
GetMeshDestination
Description

    -- returns ?
    function GMR.GetMeshDestination()
GetMeshDistance
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg xx: ?
    -- @arg yy: ?
    -- @arg zz: ?
    -- returns ?
    function GMR.GetMeshDistance(x, y, z, xx, yy, zz)
GetMeshPoints
Description

    -- returns ?
    function GMR.GetMeshPoints(entry)
GetMeshToDestination
Description

    -- returns ?
    function GMR.GetMeshToDestination()
GetMinMoneyRequired
Description

    -- returns ?
    function GMR.GetMinMoneyRequired()
GetMinimumInventorySpace
Description

    -- returns ?
    function GMR.GetMinimumInventorySpace()
GetMinimumLevel
Description

    -- returns ?
    function GMR.GetMinimumLevel()
GetMinimumLevelDefault
Description

    -- returns ?
    function GMR.GetMinimumLevelDefault()
GetMinimumLevelState
Description

    -- returns ?
    function GMR.GetMinimumLevelState()
GetMinimumLevelValue
Description

    -- returns ?
    function GMR.GetMinimumLevelValue()
GetMinimumMailingInventorySpace
Description

    -- returns ?
    function GMR.GetMinimumMailingInventorySpace()
GetMiningInfo
Description

    -- returns ?
    function GMR.GetMiningInfo()
GetMode
Description

    -- returns ?
    function GMR.GetMode(mode)
GetMount
Description

    -- returns ?
    function GMR.GetMount()
GetNearbyEnemy
Description

    -- returns ?
    function GMR.GetNearbyEnemy()
GetNearbyObjects
Description

    -- returns ?
    function GMR.GetNearbyObjects(distance)
GetNearbyPosition
Description

    -- @arg px: ?
    -- @arg py: ?
    -- @arg pz: ?
    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns ?
    function GMR.GetNearbyPosition(px, py, pz, x, y, z)
GetNearestCentralPoint
Description

    -- returns ?
    function GMR.GetNearestCentralPoint()
GetNearestMailboxPathPoint
Description

    -- returns ?
    function GMR.GetNearestMailboxPathPoint()
GetNearestObject
Description

    -- returns ?
    function GMR.GetNearestObject()
GetNearestTableEntry
Description

    -- returns ?
    function GMR.GetNearestTableEntry(t)
GetNearestVendorPathPoint
Description

    -- returns ?
    function GMR.GetNearestVendorPathPoint(vendorType)
GetNextCentralPoint
Description

    -- returns ?
    function GMR.GetNextCentralPoint()
GetNextQuest
Description

    -- returns ?
    function GMR.GetNextQuest()
GetNextTalent
Description

    -- returns ?
    function GMR.GetNextTalent()
GetNode
Description

    -- returns ?
    function GMR.GetNode()
GetNormalPositionFromPosition
Description

    -- @arg x1: ?
    -- @arg y1: ?
    -- @arg z1: ?
    -- @arg x2: ?
    -- @arg y2: ?
    -- @arg z2: ?
    -- @arg where: ?
    -- @arg distance: ?
    -- returns ?
    function GMR.GetNormalPositionFromPosition(x1, y1, z1, x2, y2, z2, where, distance)
GetNumAmmo
Description

    -- returns ?
    function GMR.GetNumAmmo()
GetNumAttackingEnemies
Description

    -- @arg unit: ?
    -- @arg distance: ?
    -- returns ?
    function GMR.GetNumAttackingEnemies(unit, distance)
GetNumBuyingAmmo
Description

    -- returns ?
    function GMR.GetNumBuyingAmmo()
GetNumBuyingDrinks
Description

    -- returns ?
    function GMR.GetNumBuyingDrinks()
GetNumBuyingFoods
Description

    -- returns ?
    function GMR.GetNumBuyingFoods()
GetNumDrink
Description

    -- returns ?
    function GMR.GetNumDrink()
GetNumDungeonTimers
Description

    -- returns ?
    function GMR.GetNumDungeonTimers()
GetNumEnemies
Description

    -- @arg unit: ?
    -- @arg distance: ?
    -- returns ?
    function GMR.GetNumEnemies(unit, distance)
GetNumEnemiesAtXYZ
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg distance: ?
    -- returns ?
    function GMR.GetNumEnemiesAtXYZ(x, y, z, distance)
GetNumFood
Description

    -- returns ?
    function GMR.GetNumFood()
GetNumFreeTalents
Description

    -- returns ?
    function GMR.GetNumFreeTalents()
GetNumFriends
Description

    -- @arg unit: ?
    -- @arg distance: ?
    -- returns ?
    function GMR.GetNumFriends(unit, distance)
GetNumPartyMembers
Description

    -- returns ?
    function GMR.GetNumPartyMembers()
GetNumQuests
Description

    -- returns ?
    function GMR.GetNumQuests()
GetNumRunes
Description

    -- returns ?
    function GMR.GetNumRunes()
GetNumSurroundingEnemies
Description

    -- returns ?
    function GMR.GetNumSurroundingEnemies()
GetNumericDropdownValue
Description

    -- returns ?
    function GMR.GetNumericDropdownValue(dropdown)
GetObject
Description

    -- returns ?
    function GMR.GetObject(name)
GetObjectWithFlag
Description

    -- @arg id: ?
    -- @arg dynamicFlag: ?
    -- returns ?
    function GMR.GetObjectWithFlag(id, dynamicFlag)
GetObjectWithInfo
Description

    -- returns ?
    function GMR.GetObjectWithInfo(info)
GetObjectWithXYZ
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg id: ?
    -- @arg dynamicFlag: ?
    -- returns ?
    function GMR.GetObjectWithXYZ(x, y, z, id, dynamicFlag)
GetObstacleDistance
Description

    -- returns ?
    function GMR.GetObstacleDistance()
GetOppositeFaction
Description

    -- returns ?
    function GMR.GetOppositeFaction()
GetOreMinimumValue
Description

    -- returns ?
    function GMR.GetOreMinimumValue()
GetParty1Pointer
Description

    -- returns ?
    function GMR.GetParty1Pointer()
GetParty2Pointer
Description

    -- returns ?
    function GMR.GetParty2Pointer()
GetParty3Pointer
Description

    -- returns ?
    function GMR.GetParty3Pointer()
GetParty4Pointer
Description

    -- returns ?
    function GMR.GetParty4Pointer()
GetPartyBuff
Description

    -- returns ?
    function GMR.GetPartyBuff(buff)
GetPartyBuffs
Description

    -- returns ?
    function GMR.GetPartyBuffs()
GetPartyCorpsePosition
Description

    -- returns ?
    function GMR.GetPartyCorpsePosition(unit)
GetPartyEnemy
Description

    -- returns ?
    function GMR.GetPartyEnemy()
GetPartyHealer
Description

    -- returns ?
    function GMR.GetPartyHealer()
GetPartyHealerPointer
Description

    -- returns ?
    function GMR.GetPartyHealerPointer()
GetPartyHealth
Description

    -- @arg health: ?
    -- @arg spell: ?
    -- @arg debuff: ?
    -- @arg buff: ?
    -- returns ?
    function GMR.GetPartyHealth(health, spell, debuff, buff)
GetPartyHealthOverall
Description

    -- returns ?
    function GMR.GetPartyHealthOverall()
GetPartyLeader
Description

    -- returns ?
    function GMR.GetPartyLeader()
GetPartyLeaderXYZ
Description

    -- returns ?
    function GMR.GetPartyLeaderXYZ()
GetPartyModeChannel
Description

    -- returns ?
    function GMR.GetPartyModeChannel()
GetPartyModeChannelIndex
Description

    -- returns ?
    function GMR.GetPartyModeChannelIndex()
GetPercentDropdownValue
Description

    -- returns ?
    function GMR.GetPercentDropdownValue(dropdown)
GetPetFood
Description

    -- returns ?
    function GMR.GetPetFood()
GetPetHealthFilter
Description

    -- returns ?
    function GMR.GetPetHealthFilter(spell)
GetPetPointer
Description

    -- returns ?
    function GMR.GetPetPointer()
GetPickPocketWaypointIndex
Description

    -- @arg dungeon: ?
    -- @arg location: ?
    -- returns ?
    function GMR.GetPickPocketWaypointIndex(dungeon, location)
GetPitchBetweenCoordinates
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg xx: ?
    -- @arg yy: ?
    -- @arg zz: ?
    -- returns ?
    function GMR.GetPitchBetweenCoordinates(x, y, z, xx, yy, zz)
GetPitchTurningSpeed
Description

    -- returns ?
    function GMR.GetPitchTurningSpeed()
GetPlayerAttackingEnemy
Description

    -- returns ?
    function GMR.GetPlayerAttackingEnemy()
GetPlayerAttackingPlayer
Description

    -- returns ?
    function GMR.GetPlayerAttackingPlayer()
GetPlayerPointer
Description

    -- returns ?
    function GMR.GetPlayerPointer()
GetPlayerPosition
Description

    -- returns ?
    function GMR.GetPlayerPosition()
GetPositionAroundObjectOnCircle
Description

    -- @arg object: ?
    -- @arg radius: ?
    -- returns ?
    function GMR.GetPositionAroundObjectOnCircle(object, radius)
GetPositionBehindPlayer
Description

    -- @arg object: ?
    -- @arg distance: ?
    -- returns ?
    function GMR.GetPositionBehindPlayer(object, distance)
GetPositionBetweenPositions
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg xx: ?
    -- @arg yy: ?
    -- @arg zz: ?
    -- @arg split: ?
    -- returns ?
    function GMR.GetPositionBetweenPositions(x, y, z, xx, yy, zz, split)
GetPositionFromPosition
Description

    -- @arg X: ?
    -- @arg Y: ?
    -- @arg Z: ?
    -- @arg Distance: ?
    -- @arg AngleXY: ?
    -- @arg AngleXYZ: ?
    -- returns ?
    function GMR.GetPositionFromPosition(X, Y, Z, Distance, AngleXY, AngleXYZ)
GetPositionFromPositionInLoS
Description

    -- @arg x1: ?
    -- @arg y1: ?
    -- @arg z1: ?
    -- @arg x2: ?
    -- @arg y2: ?
    -- @arg z2: ?
    -- returns ?
    function GMR.GetPositionFromPositionInLoS(x1, y1, z1, x2, y2, z2)
GetPositionsBetweenPositions
Description

    -- @arg x1: ?
    -- @arg y1: ?
    -- @arg z1: ?
    -- @arg x2: ?
    -- @arg y2: ?
    -- @arg z2: ?
    -- @arg split: ?
    -- returns ?
    function GMR.GetPositionsBetweenPositions(x1, y1, z1, x2, y2, z2, split)
GetPowerFilter
Description

    -- returns ?
    function GMR.GetPowerFilter(spell)
GetProfessionInfo
Description

    -- returns ?
    function GMR.GetProfessionInfo(skillIndex)
GetProfessionTrainer
Description

    -- returns ?
    function GMR.GetProfessionTrainer()
GetProfessions
Description

    -- returns ?
    function GMR.GetProfessions()
GetProfileContinentId
Description

    -- returns ?
    function GMR.GetProfileContinentId()
GetProfileFolders
Description

    -- returns ?
    function GMR.GetProfileFolders()
GetProfileHearthstoneBindLocation
Description

    -- returns ?
    function GMR.GetProfileHearthstoneBindLocation()
GetProfileMailbox
Description

    -- returns ?
    function GMR.GetProfileMailbox()
GetProfileName
Description

    -- returns ?
    function GMR.GetProfileName()
GetProfileType
Description

    -- returns ?
    function GMR.GetProfileType()
GetProfiles
Description

    -- returns ?
    function GMR.GetProfiles(folder)
GetPullCount
Description

    -- returns ?
    function GMR.GetPullCount()
GetPulledEnemies
Description

    -- returns ?
    function GMR.GetPulledEnemies()
GetPushoverKey
Description

    -- returns ?
    function GMR.GetPushoverKey()
GetPvPEnemy
Description

    -- returns ?
    function GMR.GetPvPEnemy()
GetQuestButton
Description

    -- returns ?
    function GMR.GetQuestButton(questType)
GetQuestGossip
Description

    -- returns ?
    function GMR.GetQuestGossip()
GetQuestId
Description

    -- returns ?
    function GMR.GetQuestId()
GetQuestNpcIds
Description

    -- returns ?
    function GMR.GetQuestNpcIds(id)
GetQuestingIndex
Description

    -- returns ?
    function GMR.GetQuestingIndex()
GetQuestingState
Description

    -- returns ?
    function GMR.GetQuestingState()
GetRace
Description

    -- returns ?
    function GMR.GetRace(unit)
GetRacialSpell
Description

    -- returns ?
    function GMR.GetRacialSpell()
GetRage
Description

    -- returns ?
    function GMR.GetRage(unit)
GetRelogTimerValue
Description

    -- returns ?
    function GMR.GetRelogTimerValue()
GetRepairStatus
Description

    -- returns ?
    function GMR.GetRepairStatus()
GetRepairValue
Description

    -- returns ?
    function GMR.GetRepairValue()
GetResurrectableMember
Description

    -- returns ?
    function GMR.GetResurrectableMember()
GetResurrectingUnit
Description

    -- returns ?
    function GMR.GetResurrectingUnit(bool)
GetSafePosition
Description

    -- returns ?
    function GMR.GetSafePosition()
GetSavedEnemy
Description

    -- returns ?
    function GMR.GetSavedEnemy()
GetSavedProfile
Description

    -- returns ?
    function GMR.GetSavedProfile()
GetSavedProfileCreator
Description

    -- returns ?
    function GMR.GetSavedProfileCreator()
GetSavedProfileFolder
Description

    -- returns ?
    function GMR.GetSavedProfileFolder()
GetSavedProfileIndex
Description

    -- returns ?
    function GMR.GetSavedProfileIndex()
GetSavedProfileType
Description

    -- returns ?
    function GMR.GetSavedProfileType()
GetSavedQuester
Description

    -- returns ?
    function GMR.GetSavedQuester()
GetScanRadius
Description

    -- returns ?
    function GMR.GetScanRadius()
GetSelectedSpecializationValue
Description

    -- returns ?
    function GMR.GetSelectedSpecializationValue()
GetShapeshift
Description

    -- returns ?
    function GMR.GetShapeshift(form)
GetShapeshiftFormManaCosts
Description

    -- returns ?
    function GMR.GetShapeshiftFormManaCosts()
GetShardDropdownValue
Description

    -- returns ?
    function GMR.GetShardDropdownValue(dropdown)
GetShardsFilter
Description

    -- returns ?
    function GMR.GetShardsFilter(spell)
GetShutdownTimerValue
Description

    -- returns ?
    function GMR.GetShutdownTimerValue()
GetSkinningDelay
Description

    -- returns ?
    function GMR.GetSkinningDelay()
GetSkinningInfo
Description

    -- returns ?
    function GMR.GetSkinningInfo()
GetSkinningObject
Description

    -- returns ?
    function GMR.GetSkinningObject()
GetSmoothPath
Description

    -- @arg path: ?
    -- @arg split: ?
    -- returns ?
    function GMR.GetSmoothPath(path, split)
GetSoulstoneCast
Description

    -- returns ?
    function GMR.GetSoulstoneCast()
GetSpecialization
Description

    -- returns ?
    function GMR.GetSpecialization()
GetSpellCooldown
Description

    -- returns ?
    function GMR.GetSpellCooldown(spell)
GetStackFilter
Description

    -- returns ?
    function GMR.GetStackFilter(spell)
GetSurroundingWaterXYZ
Description

    -- @arg points: ?
    -- @arg radius: ?
    -- returns ?
    function GMR.GetSurroundingWaterXYZ(points, radius)
GetTexture
Description

    -- returns ?
    function GMR.GetTexture(spellId)
GetThreat
Description

    -- @arg unit: ?
    -- @arg otherUnit: ?
    -- @arg var: ?
    -- @arg value: ?
    -- returns ?
    function GMR.GetThreat(unit, otherUnit, var, value)
GetTradeRecipient
Description

    -- returns ?
    function GMR.GetTradeRecipient()
GetTrainingOption
Description

    -- returns ?
    function GMR.GetTrainingOption()
GetTrainingSpell
Description

    -- returns ?
    function GMR.GetTrainingSpell()
GetTrinketInfo
Description

    -- returns ?
    function GMR.GetTrinketInfo(slot)
GetTurningSpeed
Description

    -- returns ?
    function GMR.GetTurningSpeed(type)
GetTurningSpeedExtra
Description

    -- returns ?
    function GMR.GetTurningSpeedExtra(distance)
GetUnitDropdownValue
Description

    -- returns ?
    function GMR.GetUnitDropdownValue(dropdown)
GetUnitFilter
Description

    -- returns ?
    function GMR.GetUnitFilter(spell)
GetUnitZoneId
Description

    -- returns ?
    function GMR.GetUnitZoneId(unit)
GetUnlocker
Description

    -- returns ?
    function GMR.GetUnlocker(x)
GetUsableItem
Description

    -- returns ?
    function GMR.GetUsableItem()
GetVehicleSpeed
Description

    -- returns ?
    function GMR.GetVehicleSpeed()
GetVendor
Description

    -- returns ?
    function GMR.GetVendor(vendor)
GetVendorMode
Description

    -- @arg x: ?
    -- @arg bool: ?
    -- returns ?
    function GMR.GetVendorMode(x, bool)
GetVendorPath
Description

    -- returns ?
    function GMR.GetVendorPath(vendorType)
GetWeaponDropdownValue
Description

    -- returns ?
    function GMR.GetWeaponDropdownValue(dropdown)
GetWeaponFilter
Description

    -- returns ?
    function GMR.GetWeaponFilter(spell)
GetWeaponStatus
Description

    -- returns ?
    function GMR.GetWeaponStatus()
GetWhisperResponse
Description

    -- returns ?
    function GMR.GetWhisperResponse(str)
GetWoWVisionToken
Description

    -- returns ?
    function GMR.GetWoWVisionToken()
GetX
Description

    -- returns ?
    function GMR.GetX(word)
GetYawTurningSpeed
Description

    -- returns ?
    function GMR.GetYawTurningSpeed()
GetZCoordinate
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg r: ?
    -- returns ?
    function GMR.GetZCoordinate(x, y, r)
GetZoneId
Description

    -- returns ?
    function GMR.GetZoneId()
GryphonMasterHandler
Description

    -- @arg gryphonX: ?
    -- @arg gryphonY: ?
    -- @arg gryphonZ: ?
    -- @arg gryphonId: ?
    -- @arg gryphonDestX: ?
    -- @arg gryphonDestY: ?
    -- @arg gryphonDestZ: ?
    -- @arg gryphonDestId: ?
    -- @arg nodeX: ?
    -- @arg nodeY: ?
    function GMR.GryphonMasterHandler(gryphonX, gryphonY, gryphonZ, gryphonId, gryphonDestX, gryphonDestY, gryphonDestZ, gryphonDestId, nodeX, nodeY)
GuidToLetter
Description

    function GMR.GuidToLetter(guid)
HasBuff
Description

    -- @arg unit: ?
    -- @arg buff: ?
    -- @arg byPlayer: ?
    function GMR.HasBuff(unit, buff, byPlayer)
HasBuffId
Description

    -- @arg unit: ?
    -- @arg buffId: ?
    -- @arg byPlayer: ?
    function GMR.HasBuffId(unit, buffId, byPlayer)
HasBuffStacks
Description

    -- @arg unit: ?
    -- @arg buff: ?
    -- @arg count: ?
    function GMR.HasBuffStacks(unit, buff, count)
HasDebuff
Description

    -- @arg unit: ?
    -- @arg debuff: ?
    function GMR.HasDebuff(unit, debuff)
HasHerbalism
Description

    function GMR.HasHerbalism()
HasMinimumSkillLevel
Description

    -- @arg prof: ?
    -- @arg object: ?
    function GMR.HasMinimumSkillLevel(prof, object)
HasMining
Description

    function GMR.HasMining()
HasMoney
Description

    function GMR.HasMoney(amount)
HasPlayerBuff
Description

    -- @arg unit: ?
    -- @arg buff: ?
    function GMR.HasPlayerBuff(unit, buff)
HasPlayerDebuff
Description

    -- @arg unit: ?
    -- @arg debuff: ?
    function GMR.HasPlayerDebuff(unit, debuff)
HasPlayerDebuffStacks
Description

    -- @arg unit: ?
    -- @arg debuff: ?
    -- @arg count: ?
    function GMR.HasPlayerDebuffStacks(unit, debuff, count)
HasSkinning
Description

    function GMR.HasSkinning()
HasTalent
Description

    -- @arg talent: ?
    -- @arg points: ?
    function GMR.HasTalent(talent, points)
HasToFight
Description

    function GMR.HasToFight()
HasVendorMount
Description

    function GMR.HasVendorMount()
Heal
Description

    function GMR.Heal(unit)
HealthstoneExists
Description

    function GMR.HealthstoneExists()
HideErrors
Description

    function GMR.HideErrors()
HideUnavailableTrainerSpells
Description

    function GMR.HideUnavailableTrainerSpells()
ImportSettings
Description

    -- @arg name: ?
    -- @arg folder: ?
    function GMR.ImportSettings(name, folder)
InCombat
Description

    -- @arg unit: ?
    -- @arg enemyExists: ?
    function GMR.InCombat(unit, enemyExists)
InFrontOfCamera
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    function GMR.InFrontOfCamera(x, y, z)
InLoS
Description

    -- @arg unit: ?
    -- @arg otherUnit: ?
    function GMR.InLoS(unit, otherUnit)
InMeeleRange
Description

    -- @arg unit: ?
    -- @arg otherUnit: ?
    -- @arg class: ?
    function GMR.InMeeleRange(unit, otherUnit, class)
IncreaseProfileHeight
Description

    function GMR.IncreaseProfileHeight(height)
Interact
Description

    function GMR.Interact(object)
InteractVendor
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg id: ?
    function GMR.InteractVendor(x, y, z, id)
IsAdmin
Description

    -- returns boolean
    function GMR.IsAdmin()
IsAlive
Description

    -- returns boolean
    function GMR.IsAlive(unit)
IsAmmoBag
Description

    -- returns boolean
    function GMR.IsAmmoBag(slot)
IsAmmoEquipped
Description

    -- returns boolean
    function GMR.IsAmmoEquipped()
IsAmmoItem
Description

    -- returns boolean
    function GMR.IsAmmoItem(itemId)
IsAoECastable
Description

    -- @arg spell: ?
    -- @arg unit: ?
    -- returns boolean
    function GMR.IsAoECastable(spell, unit)
IsArrayQuestComplete
Description

    -- returns boolean
    function GMR.IsArrayQuestComplete(i)
IsAttackingHealer
Description

    -- returns boolean
    function GMR.IsAttackingHealer(enemy)
IsAttackingLeader
Description

    -- returns boolean
    function GMR.IsAttackingLeader(enemy)
IsAvoidingPvP
Description

    -- returns boolean
    function GMR.IsAvoidingPvP()
IsBandage
Description

    -- returns boolean
    function GMR.IsBandage(itemId)
IsBandaging
Description

    -- returns boolean
    function GMR.IsBandaging(unit)
IsBattlegroundFinished
Description

    -- returns boolean
    function GMR.IsBattlegroundFinished()
IsBattlegroundRoleSelected
Description

    -- returns boolean
    function GMR.IsBattlegroundRoleSelected()
IsBlacklistedArea
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsBlacklistedArea(x, y, z)
IsBlacklistedEnemyAttacking
Description

    -- returns boolean
    function GMR.IsBlacklistedEnemyAttacking()
IsBlacklistedGUID
Description

    -- returns boolean
    function GMR.IsBlacklistedGUID(object)
IsBlacklistedId
Description

    -- returns boolean
    function GMR.IsBlacklistedId(object)
IsBlacklistedItem
Description

    -- returns boolean
    function GMR.IsBlacklistedItem(itemName)
IsBlacklistedNode
Description

    -- returns boolean
    function GMR.IsBlacklistedNode(object)
IsBuying
Description

    -- returns boolean
    function GMR.IsBuying(vendor)
IsCachedEnemyNearPosition
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsCachedEnemyNearPosition(x, y, z)
IsCastable
Description

    -- @arg spell: ?
    -- @arg unit: ?
    -- @arg range: ?
    -- @arg otherUnit: ?
    -- @arg ignoreMana: ?
    -- @arg ignoreCooldown: ?
    -- @arg hasItem: ?
    -- returns boolean
    function GMR.IsCastable(spell, unit, range, otherUnit, ignoreMana, ignoreCooldown, hasItem)
IsCastableDistance
Description

    -- @arg spell: ?
    -- @arg unit: ?
    -- @arg distance: ?
    -- returns boolean
    function GMR.IsCastableDistance(spell, unit, distance)
IsCasting
Description

    -- returns boolean
    function GMR.IsCasting(unit)
IsCentralObject
Description

    -- returns boolean
    function GMR.IsCentralObject(object)
IsCentralPointInRange
Description

    -- returns boolean
    function GMR.IsCentralPointInRange()
IsChecked
Description

    -- returns boolean
    function GMR.IsChecked(var)
IsCheckedItem
Description

    -- returns boolean
    function GMR.IsCheckedItem(item)
IsCheckedSpell
Description

    -- returns boolean
    function GMR.IsCheckedSpell(spell)
IsClassTrainerNeeded
Description

    -- returns boolean
    function GMR.IsClassTrainerNeeded()
IsCleansable
Description

    -- @arg unit: ?
    -- @arg debuffType: ?
    -- returns boolean
    function GMR.IsCleansable(unit, debuffType)
IsClickedDungeonObject
Description

    -- returns boolean
    function GMR.IsClickedDungeonObject(x)
IsCombatStrafingAllowed
Description

    -- returns boolean
    function GMR.IsCombatStrafingAllowed()
IsConjurable
Description

    -- returns boolean
    function GMR.IsConjurable(foodType)
IsConjuredItem
Description

    -- returns boolean
    function GMR.IsConjuredItem(itemId)
IsConnectionPointReachable
Description

    -- @arg destX: ?
    -- @arg destY: ?
    -- @arg destZ: ?
    -- returns boolean
    function GMR.IsConnectionPointReachable(destX, destY, destZ)
IsCustomObjectId
Description

    -- returns boolean
    function GMR.IsCustomObjectId(object)
IsCustomPathHandling
Description

    -- returns boolean
    function GMR.IsCustomPathHandling()
IsDead
Description

    -- returns boolean
    function GMR.IsDead(unit)
IsDeathSkipping
Description

    -- returns boolean
    function GMR.IsDeathSkipping()
IsDejunkActive
Description

    -- returns boolean
    function GMR.IsDejunkActive()
IsDisenchantingValid
Description

    -- returns boolean
    function GMR.IsDisenchantingValid()
IsDrinkable
Description

    -- returns boolean
    function GMR.IsDrinkable(item)
IsDrinking
Description

    -- returns boolean
    function GMR.IsDrinking(unit)
IsDrowning
Description

    -- returns boolean
    function GMR.IsDrowning()
IsDungeonCompleted
Description

    -- returns boolean
    function GMR.IsDungeonCompleted()
IsDungeonProfile
Description

    -- returns boolean
    function GMR.IsDungeonProfile()
IsEatable
Description

    -- returns boolean
    function GMR.IsEatable(item)
IsEating
Description

    -- returns boolean
    function GMR.IsEating(unit)
IsEnemyNearPosition
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsEnemyNearPosition(x, y, z)
IsEnemyWithIdAttacking
Description

    -- returns boolean
    function GMR.IsEnemyWithIdAttacking(id)
IsEvadingEnemy
Description

    -- returns boolean
    function GMR.IsEvadingEnemy(object)
IsExecuting
Description

    -- returns boolean
    function GMR.IsExecuting()
IsFactionNPC
Description

    -- returns boolean
    function GMR.IsFactionNPC(unit)
IsFishing
Description

    -- returns boolean
    function GMR.IsFishing()
IsFishingLureApplyable
Description

    -- returns boolean
    function GMR.IsFishingLureApplyable()
IsFlaggedObjectId
Description

    -- returns boolean
    function GMR.IsFlaggedObjectId(id)
IsFlamestrikeUsable
Description

    -- returns boolean
    function GMR.IsFlamestrikeUsable()
IsFleeingEnemy
Description

    -- returns boolean
    function GMR.IsFleeingEnemy(unit)
IsFlightmasterDiscoverable
Description

    -- returns boolean
    function GMR.IsFlightmasterDiscoverable()
IsFlyable
Description

    -- returns boolean
    function GMR.IsFlyable()
IsGhost
Description

    -- returns boolean
    function GMR.IsGhost(unit)
IsGossipButtonVisible
Description

    -- returns boolean
    function GMR.IsGossipButtonVisible(index)
IsGroundPosition
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsGroundPosition(x, y, z)
IsGryphonMasterDenied
Description

    -- returns boolean
    function GMR.IsGryphonMasterDenied()
IsGryphonMasterKnown
Description

    -- @arg nodeX: ?
    -- @arg nodeY: ?
    -- returns boolean
    function GMR.IsGryphonMasterKnown(nodeX, nodeY)
IsGryphonMasterRequired
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsGryphonMasterRequired(x, y, z)
IsGryphonMasterStored
Description

    -- @arg nodeX: ?
    -- @arg nodeY: ?
    -- returns boolean
    function GMR.IsGryphonMasterStored(nodeX, nodeY)
IsHealthPotion
Description

    -- returns boolean
    function GMR.IsHealthPotion(itemId)
IsHearthstoneSetable
Description

    -- returns boolean
    function GMR.IsHearthstoneSetable()
IsHerbId
Description

    -- returns boolean
    function GMR.IsHerbId(object)
IsHyperspawnFarming
Description

    -- returns boolean
    function GMR.IsHyperspawnFarming(spawnType)
IsHyperspawnProfile
Description

    -- returns boolean
    function GMR.IsHyperspawnProfile()
IsIdling
Description

    -- returns boolean
    function GMR.IsIdling()
IsIgnoringCombat
Description

    -- returns boolean
    function GMR.IsIgnoringCombat()
IsImmune
Description

    -- returns boolean
    function GMR.IsImmune(unit)
IsInAuberdine
Description

    -- returns boolean
    function GMR.IsInAuberdine()
IsInBaradinBay
Description

    -- returns boolean
    function GMR.IsInBaradinBay()
IsInBattleground
Description

    -- returns boolean
    function GMR.IsInBattleground()
IsInDeeprunTramZone
Description

    -- returns boolean
    function GMR.IsInDeeprunTramZone()
IsInLoadingScreen
Description

    -- returns boolean
    function GMR.IsInLoadingScreen()
IsInPartyMode
Description

    -- returns boolean
    function GMR.IsInPartyMode()
IsInPreparationRoom
Description

    -- returns boolean
    function GMR.IsInPreparationRoom()
IsInVehicle
Description

    -- returns boolean
    function GMR.IsInVehicle()
IsInVendorMode
Description

    -- returns boolean
    function GMR.IsInVendorMode()
IsInteractingWithTrainer
Description

    -- returns boolean
    function GMR.IsInteractingWithTrainer()
IsInterruptable
Description

    -- returns boolean
    function GMR.IsInterruptable(unit)
IsInvalidMesh
Description

    -- @arg object: ?
    -- @arg distance: ?
    -- returns boolean
    function GMR.IsInvalidMesh(object, distance)
IsInvalidVendor
Description

    -- returns boolean
    function GMR.IsInvalidVendor(id)
IsItemDisenchantable
Description

    -- returns boolean
    function GMR.IsItemDisenchantable(itemId)
IsItemInBags
Description

    -- returns boolean
    function GMR.IsItemInBags(itemId)
IsLatinAlphabet
Description

    -- returns boolean
    function GMR.IsLatinAlphabet()
IsLibDrawValid
Description

    -- returns boolean
    function GMR.IsLibDrawValid()
IsLoSMeshing
Description

    -- returns boolean
    function GMR.IsLoSMeshing()
IsLootedObject
Description

    -- returns boolean
    function GMR.IsLootedObject(corpse)
IsLooting
Description

    -- returns boolean
    function GMR.IsLooting()
IsMageInParty
Description

    -- returns boolean
    function GMR.IsMageInParty()
IsMailboxSet
Description

    -- returns boolean
    function GMR.IsMailboxSet()
IsMailing
Description

    -- returns boolean
    function GMR.IsMailing()
IsMailingItem
Description

    -- returns boolean
    function GMR.IsMailingItem(itemName)
IsMailingWhitelisted
Description

    -- returns boolean
    function GMR.IsMailingWhitelisted(itemName)
IsManaPotion
Description

    -- returns boolean
    function GMR.IsManaPotion(itemId)
IsMassQuestId
Description

    -- returns boolean
    function GMR.IsMassQuestId(id)
IsMeshAreaBlacklisted
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsMeshAreaBlacklisted(x, y, z)
IsMeshPointSkipable
Description

    -- returns boolean
    function GMR.IsMeshPointSkipable(index)
IsMountDenied
Description

    -- returns boolean
    function GMR.IsMountDenied()
IsMountStuck
Description

    -- returns boolean
    function GMR.IsMountStuck()
IsMountable
Description

    -- returns boolean
    function GMR.IsMountable()
IsMoving
Description

    -- returns boolean
    function GMR.IsMoving(unit)
IsMovingValid
Description

    -- returns boolean
    function GMR.IsMovingValid()
IsNearDestination
Description

    -- returns boolean
    function GMR.IsNearDestination()
IsNearVendor
Description

    -- returns boolean
    function GMR.IsNearVendor(vendor)
IsNearWaterSurface
Description

    -- returns boolean
    function GMR.IsNearWaterSurface()
IsNodeId
Description

    -- returns boolean
    function GMR.IsNodeId(object)
IsNodeMaxGatheringRangeRequired
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsNodeMaxGatheringRangeRequired(x, y, z)
IsNodeTrivial
Description

    -- returns boolean
    function GMR.IsNodeTrivial(object)
IsObjectCreatureType
Description

    -- @arg object: ?
    -- @arg type: ?
    -- returns boolean
    function GMR.IsObjectCreatureType(object, type)
IsObjectFound
Description

    -- returns boolean
    function GMR.IsObjectFound(object)
IsObjectIndoors
Description

    -- returns boolean
    function GMR.IsObjectIndoors(object)
IsObjectPickPocketable
Description

    -- returns boolean
    function GMR.IsObjectPickPocketable(object)
IsObjectPosition
Description

    -- @arg object: ?
    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg r: ?
    -- returns boolean
    function GMR.IsObjectPosition(object, x, y, z, r)
IsObjectSet
Description

    -- returns boolean
    function GMR.IsObjectSet()
IsObjectTapDenied
Description

    -- @arg object: ?
    -- @arg force: ?
    -- returns boolean
    function GMR.IsObjectTapDenied(object, force)
IsObjectZValid
Description

    -- returns boolean
    function GMR.IsObjectZValid(object)
IsOnExilesReachShip
Description

    -- returns boolean
    function GMR.IsOnExilesReachShip()
IsOnMeshPoint
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg r: ?
    -- returns boolean
    function GMR.IsOnMeshPoint(x, y, z, r)
IsOreId
Description

    -- returns boolean
    function GMR.IsOreId(object)
IsOutdoors
Description

    -- returns boolean
    function GMR.IsOutdoors()
IsPaidPack
Description

    -- returns boolean
    function GMR.IsPaidPack(pack)
IsPartyAssistant
Description

    -- returns boolean
    function GMR.IsPartyAssistant()
IsPartyEnemy
Description

    -- returns boolean
    function GMR.IsPartyEnemy(enemy)
IsPartyGUID
Description

    -- returns boolean
    function GMR.IsPartyGUID(guid)
IsPartyLeaderInInstance
Description

    -- returns boolean
    function GMR.IsPartyLeaderInInstance()
IsPartyMember
Description

    -- returns boolean
    function GMR.IsPartyMember(name)
IsPartyMemberResurrectable
Description

    -- returns boolean
    function GMR.IsPartyMemberResurrectable()
IsPartyMissingGoods
Description

    -- returns boolean
    function GMR.IsPartyMissingGoods()
IsPartyPreparing
Description

    -- returns boolean
    function GMR.IsPartyPreparing()
IsPartyRecovering
Description

    -- returns boolean
    function GMR.IsPartyRecovering()
IsPartyTogether
Description

    -- returns boolean
    function GMR.IsPartyTogether()
IsPetDenied
Description

    -- returns boolean
    function GMR.IsPetDenied()
IsPetStarving
Description

    -- returns boolean
    function GMR.IsPetStarving()
IsPlayerPosition
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg r: ?
    -- returns boolean
    function GMR.IsPlayerPosition(x, y, z, r)
IsPlayerStealthed
Description

    -- returns boolean
    function GMR.IsPlayerStealthed()
IsPlayerXY
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg r: ?
    -- returns boolean
    function GMR.IsPlayerXY(x, y, r)
IsPointInTheAir
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsPointInTheAir(x, y, z)
IsPoisonItem
Description

    -- returns boolean
    function GMR.IsPoisonItem(item)
IsPositionBelowTerrain
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsPositionBelowTerrain(x, y, z)
IsPositionInArea
Description

    -- @arg area: ?
    -- @arg x: ?
    -- @arg y: ?
    -- returns boolean
    function GMR.IsPositionInArea(area, x, y)
IsPositionInAuberdine
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsPositionInAuberdine(x, y, z)
IsPositionInDunMorogh
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsPositionInDunMorogh(x, y, z)
IsPositionInLoS
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsPositionInLoS(x, y, z)
IsPositionInPolygon
Description

    -- @arg polygon: ?
    -- @arg point: ?
    -- returns boolean
    function GMR.IsPositionInPolygon(polygon, point)
IsPositionInTeldrassil
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsPositionInTeldrassil(x, y, z)
IsPositionInThunderBluff
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsPositionInThunderBluff(x, y, z)
IsPositionInsideCave
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsPositionInsideCave(x, y, z)
IsPositionUnderwater
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsPositionUnderwater(x, y, z)
IsPreparing
Description

    -- returns boolean
    function GMR.IsPreparing()
IsProwlCondition
Description

    -- returns boolean
    function GMR.IsProwlCondition(condition)
IsQuestActive
Description

    -- returns boolean
    function GMR.IsQuestActive(id)
IsQuestButtonVisible
Description

    -- returns boolean
    function GMR.IsQuestButtonVisible(index)
IsQuestCompletable
Description

    -- returns boolean
    function GMR.IsQuestCompletable(id)
IsQuestCompleted
Description

    -- returns boolean
    function GMR.IsQuestCompleted(id)
IsQuestEnemyId
Description

    -- returns boolean
    function GMR.IsQuestEnemyId(id)
IsQuestEnemySet
Description

    -- returns boolean
    function GMR.IsQuestEnemySet()
IsQuestTraveling
Description

    -- returns boolean
    function GMR.IsQuestTraveling()
IsQuesting
Description

    -- returns boolean
    function GMR.IsQuesting()
IsRangedEquipped
Description

    -- returns boolean
    function GMR.IsRangedEquipped()
IsRecovering
Description

    -- returns boolean
    function GMR.IsRecovering(update)
IsRefillDenied
Description

    -- returns boolean
    function GMR.IsRefillDenied()
IsRepairing
Description

    -- returns boolean
    function GMR.IsRepairing()
IsRepeatableQuestComplete
Description

    -- returns boolean
    function GMR.IsRepeatableQuestComplete(questId)
IsRepopAllowed
Description

    -- returns boolean
    function GMR.IsRepopAllowed()
IsSelling
Description

    -- returns boolean
    function GMR.IsSelling()
IsShapeshiftable
Description

    -- returns boolean
    function GMR.IsShapeshiftable()
IsShapeshifted
Description

    -- returns boolean
    function GMR.IsShapeshifted()
IsShapeshiftedCastable
Description

    -- @arg spell: ?
    -- @arg unit: ?
    -- returns boolean
    function GMR.IsShapeshiftedCastable(spell, unit)
IsSkinnable
Description

    -- returns boolean
    function GMR.IsSkinnable(object)
IsSkinnedObject
Description

    -- returns boolean
    function GMR.IsSkinnedObject(corpse)
IsSpeedUpDenied
Description

    -- returns boolean
    function GMR.IsSpeedUpDenied()
IsSpellImmune
Description

    -- @arg spellName: ?
    -- @arg unit: ?
    -- returns boolean
    function GMR.IsSpellImmune(spellName, unit)
IsSpellKnown
Description

    -- returns boolean
    function GMR.IsSpellKnown(spell)
IsSpellTrainable
Description

    -- returns boolean
    function GMR.IsSpellTrainable(id)
IsSpellTraining
Description

    -- returns boolean
    function GMR.IsSpellTraining()
IsSpellUsable
Description

    -- @arg spell: ?
    -- @arg unit: ?
    -- returns boolean
    function GMR.IsSpellUsable(spell, unit)
IsStandingCentral
Description

    -- returns boolean
    function GMR.IsStandingCentral()
IsStandingDistanced
Description

    -- returns boolean
    function GMR.IsStandingDistanced()
IsStealthCondition
Description

    -- returns boolean
    function GMR.IsStealthCondition(condition)
IsSummonedByPlayer
Description

    -- returns boolean
    function GMR.IsSummonedByPlayer(object)
IsTableEntry
Description

    -- @arg t: ?
    -- @arg entry: ?
    -- returns boolean
    function GMR.IsTableEntry(t, entry)
IsTableSortable
Description

    -- returns boolean
    function GMR.IsTableSortable(t)
IsTamingUnit
Description

    -- returns boolean
    function GMR.IsTamingUnit(object)
IsTargetPosition
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg r: ?
    -- returns boolean
    function GMR.IsTargetPosition(x, y, z, r)
IsTargetable
Description

    -- @arg object: ?
    -- @arg bool: ?
    -- returns boolean
    function GMR.IsTargetable(object, bool)
IsTargetless
Description

    -- returns boolean
    function GMR.IsTargetless(object)
IsTempBlacklistedArea
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- returns boolean
    function GMR.IsTempBlacklistedArea(x, y, z)
IsTotem
Description

    -- returns boolean
    function GMR.IsTotem(object)
IsTraceValid
Description

    -- @arg fromX: ?
    -- @arg fromY: ?
    -- @arg fromZ: ?
    -- @arg toX: ?
    -- @arg toY: ?
    -- @arg toZ: ?
    -- returns boolean
    function GMR.IsTraceValid(fromX, fromY, fromZ, toX, toY, toZ)
IsTrainerDisplayingUnavailableSpells
Description

    -- returns boolean
    function GMR.IsTrainerDisplayingUnavailableSpells()
IsTrainerFrameShown
Description

    -- returns boolean
    function GMR.IsTrainerFrameShown()
IsTrainerTarget
Description

    -- returns boolean
    function GMR.IsTrainerTarget(id)
IsTrainingDummy
Description

    -- returns boolean
    function GMR.IsTrainingDummy(object)
IsTrainingSpellAvailable
Description

    -- returns boolean
    function GMR.IsTrainingSpellAvailable()
IsTrinketUsable
Description

    -- returns boolean
    function GMR.IsTrinketUsable(trinket)
IsTurnInSkipped
Description

    -- returns boolean
    function GMR.IsTurnInSkipped()
IsUnitFlying
Description

    -- returns boolean
    function GMR.IsUnitFlying(unit)
IsUnitKilledByPlayer
Description

    -- returns boolean
    function GMR.IsUnitKilledByPlayer(unit)
IsUnitWalking
Description

    -- returns boolean
    function GMR.IsUnitWalking(unit)
IsUnstuckEnabled
Description

    -- returns boolean
    function GMR.IsUnstuckEnabled()
IsUnstuckPathing
Description

    -- returns boolean
    function GMR.IsUnstuckPathing()
IsUsingCTM
Description

    -- returns boolean
    function GMR.IsUsingCTM()
IsUsingPointSystem
Description

    -- returns boolean
    function GMR.IsUsingPointSystem()
IsValidDrink
Description

    -- returns boolean
    function GMR.IsValidDrink(itemId)
IsValidFood
Description

    -- returns boolean
    function GMR.IsValidFood(itemId)
IsValidStringIndex
Description

    -- @arg string: ?
    -- @arg stringToFind: ?
    -- returns boolean
    function GMR.IsValidStringIndex(string, stringToFind)
IsVendorId
Description

    -- returns boolean
    function GMR.IsVendorId(id)
IsVendorPosition
Description

    -- returns boolean
    function GMR.IsVendorPosition(range)
IsVendorSet
Description

    -- returns boolean
    function GMR.IsVendorSet(vendor)
IsVendoring
Description

    -- returns boolean
    function GMR.IsVendoring()
IsWandUsable
Description

    -- returns boolean
    function GMR.IsWandUsable()
IsWanding
Description

    -- returns boolean
    function GMR.IsWanding()
IsWarriorCastable
Description

    -- @arg spell: ?
    -- @arg unit: ?
    -- returns boolean
    function GMR.IsWarriorCastable(spell, unit)
IsWeapon
Description

    -- returns boolean
    function GMR.IsWeapon(hand)
IsWhitelistedItem
Description

    -- returns boolean
    function GMR.IsWhitelistedItem(itemName)
ItemExists
Description

    function GMR.ItemExists(itemId)
ItemHandler
Description

    function GMR.ItemHandler()
JoinPartyModeChannel
Description

    function GMR.JoinPartyModeChannel()
LaunchQuester
Description

    function GMR.LaunchQuester(bool)
LoadCustomQuestingCode
Description

    function GMR.LoadCustomQuestingCode()
LoadFile
Description

    function GMR.LoadFile(file)
LoadHearthstoneBindLocation
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg id: ?
    -- @arg continent: ?
    function GMR.LoadHearthstoneBindLocation(x, y, z, id, continent)
LoadNextQuest
Description

    function GMR.LoadNextQuest()
LoadPickPocketHandler
Description

    function GMR.LoadPickPocketHandler(dungeon)
LoadPlugins
Description

    function GMR.LoadPlugins()
LoadProfile
Description

    -- @arg folder: ?
    -- @arg name: ?
    function GMR.LoadProfile(folder, name)
LoadProfile_GUI
Description

    -- @arg folder: ?
    -- @arg name: ?
    function GMR.LoadProfile_GUI(folder, name)
LoadQuester
Description

    function GMR.LoadQuester(questerName)
LoadVariables
Description

    function GMR.LoadVariables()
Log
Description

    function GMR.Log(msg)
LogoutTimerHandler
Description

    function GMR.LogoutTimerHandler()
MailboxHandler
Description

    function GMR.MailboxHandler()
MailboxPathHandler
Description

    function GMR.MailboxPathHandler(direction)
MapMove
Description

    function GMR.MapMove()
MerchantMenu
Description

    function GMR.MerchantMenu()
Mesh
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg pathEnd: ?
    function GMR.Mesh(x, y, z, pathEnd)
MeshCallback
Description

    function GMR.MeshCallback(index)
MeshHandler
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg pathEnd: ?
    function GMR.MeshHandler(x, y, z, pathEnd)
MeshInLoS
Description

    function GMR.MeshInLoS()
MeshJump
Description

    function GMR.MeshJump()
MeshMovementHandler
Description

    function GMR.MeshMovementHandler(self)
MeshTo
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg pathEnd: ?
    function GMR.MeshTo(x, y, z, pathEnd)
MessageBox
Description

    function GMR.MessageBox(text)
ModifyPath
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg xx: ?
    -- @arg yy: ?
    -- @arg zz: ?
    -- @arg dir: ?
    -- @arg distance: ?
    function GMR.ModifyPath(x, y, z, xx, yy, zz, dir, distance)
Mount
Description

    function GMR.Mount()
MountVendoring
Description

    function GMR.MountVendoring()
MouseoverGryphonMaster
Description

    function GMR.MouseoverGryphonMaster(frame)
MoveBehindTargetOnDebuffs
Description

    function GMR.MoveBehindTargetOnDebuffs(debuffs)
MovementHandler
Description

    function GMR.MovementHandler()
MovementHumanizer
Description

    function GMR.MovementHumanizer()
NavigatorMounts
Description

    function GMR.NavigatorMounts()
NodeBlacklistHandler
Description

    function GMR.NodeBlacklistHandler()
NormalizePitch
Description

    function GMR.NormalizePitch(pitch)
Notify
Description

    function GMR.Notify(text)
ObfuscateString
Description

    function GMR.ObfuscateString(name)
ObfuscateUnitPosition
Description

    function GMR.ObfuscateUnitPosition(unit)
ObjectTarget
Description

    function GMR.ObjectTarget(unit)
OffMeshHandler
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    function GMR.OffMeshHandler(x, y, z)
OpenURL
Description

    function GMR.OpenURL(x)
OverrideCentralPoint
Description

    -- @arg index: ?
    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    function GMR.OverrideCentralPoint(index, x, y, z)
PartyMovement
Description

    function GMR.PartyMovement()
PetPathUnavailable
Description

    function GMR.PetPathUnavailable()
PlaySound
Description

    function GMR.PlaySound(file)
PlayerHasAura
Description

    function GMR.PlayerHasAura()
PlayerHasBubble
Description

    function GMR.PlayerHasBubble()
PlayerHasEnemies
Description

    function GMR.PlayerHasEnemies()
PlayerHasPet
Description

    function GMR.PlayerHasPet()
PlayerHasSeal
Description

    function GMR.PlayerHasSeal()
PlayerHasSettingsFile
Description

    function GMR.PlayerHasSettingsFile()
Prepare
Description

    function GMR.Prepare()
PreventDrowning
Description

    function GMR.PreventDrowning()
Print
Description

    function GMR.Print(msg)
ProfileConnector
Description

    function GMR.ProfileConnector()
ProfileExists
Description

    -- @arg folder: ?
    -- @arg name: ?
    function GMR.ProfileExists(folder, name)
ProfileJumpXYZ
Description

    function GMR.ProfileJumpXYZ()
QuestHandler
Description

    function GMR.QuestHandler()
QuestSettingsHandler
Description

    function GMR.QuestSettingsHandler(questType)
AvoidAoE
Description

    function GMR.Questing.AvoidAoE(id)
BlacklistGUID
Description

    function GMR.Questing.BlacklistGUID(guid)
CastSpellOnNpc
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg npcId: ?
    -- @arg spellId: ?
    -- @arg distance: ?
    function GMR.Questing.CastSpellOnNpc(x, y, z, npcId, spellId, distance)
EmoteAtNpc
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg npcId: ?
    -- @arg emote: ?
    -- @arg distance: ?
    function GMR.Questing.EmoteAtNpc(x, y, z, npcId, emote, distance)
ExtraActionButton1
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    function GMR.Questing.ExtraActionButton1(x, y, z)
FleeTo
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    function GMR.Questing.FleeTo(x, y, z)
FollowNpc
Description

    -- @arg id: ?
    -- @arg distance: ?
    function GMR.Questing.FollowNpc(id, distance)
GetGossipOption
Description

    -- returns ?
    function GMR.Questing.GetGossipOption()
GetObjectiveFulfilled
Description

    -- @arg questId: ?
    -- @arg index: ?
    -- returns ?
    function GMR.Questing.GetObjectiveFulfilled(questId, index)
GetQuestInfo
Description

    -- returns ?
    function GMR.Questing.GetQuestInfo(questId)
GossipWith
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg id: ?
    -- @arg delay: ?
    -- @arg distance: ?
    -- @arg buttonIndex: ?
    function GMR.Questing.GossipWith(x, y, z, id, delay, distance, buttonIndex)
InteractWith
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg id: ?
    -- @arg dynamicFlag: ?
    -- @arg distance: ?
    -- @arg delay: ?
    function GMR.Questing.InteractWith(x, y, z, id, dynamicFlag, distance, delay)
IsAutoBlacklisting
Description

    -- returns boolean
    function GMR.Questing.IsAutoBlacklisting()
IsBlacklistedObject
Description

    -- returns boolean
    function GMR.Questing.IsBlacklistedObject(object)
IsObjectiveCompleted
Description

    -- @arg questId: ?
    -- @arg index: ?
    -- returns boolean
    function GMR.Questing.IsObjectiveCompleted(questId, index)
KillEnemy
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg id: ?
    function GMR.Questing.KillEnemy(x, y, z, id)
MoveTo
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    function GMR.Questing.MoveTo(x, y, z)
UseExtraActionButton1
Description

    function GMR.Questing.UseExtraActionButton1(id)
UseItemOnGround
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg itemId: ?
    -- @arg distance: ?
    function GMR.Questing.UseItemOnGround(x, y, z, itemId, distance)
UseItemOnNpc
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg npcId: ?
    -- @arg itemId: ?
    -- @arg distance: ?
    function GMR.Questing.UseItemOnNpc(x, y, z, npcId, itemId, distance)
UseItemOnPosition
Description

    -- @arg x: ?
    -- @arg y: ?
    -- @arg z: ?
    -- @arg itemId: ?
    -- @arg distance: ?
    function GMR.Questing.UseItemOnPosition(x, y, z, itemId, distance)
QueueForBattleground
Description

    function GMR.QueueForBattleground()
Recover
Description

    function GMR.Recover()
RecoverStealthed
Description

    function GMR.RecoverStealthed()
RemoveBlacklistItem
Description

    function GMR.RemoveBlacklistItem(itemId)
RemoveCentralPoint
Description

    function GMR.RemoveCentralPoint(index)
RemoveMailingItem
Description

    function GMR.RemoveMailingItem(itemId)
RemoveTableEntries
Description

    -- @arg t: ?
    -- @arg num: ?
    function GMR.RemoveTableEntries(t, num)
RepairEquipment
Description

    function GMR.RepairEquipment()
ReplaceSpecialChars
Description

    function GMR.ReplaceSpecialChars(str)
Repop
Description

    function GMR.Repop()
RequestFile
Description

    -- @arg owner: ?
    -- @arg file: ?
    function GMR.RequestFile(owner, file)
RequestPaidProfile
Description

    -- @arg packName: ?
    -- @arg profileName: ?
    function GMR.RequestPaidProfile(packName, profileName)
RequestPartyLead
Description

    function GMR.RequestPartyLead()
RequestQuester
Description

    -- @arg owner: ?
    -- @arg file: ?
    function GMR.RequestQuester(owner, file)
ResetClass
Description

    function GMR.ResetClass()
ResetClickedDungeonObjects
Description

    function GMR.ResetClickedDungeonObjects()
ResetDistanceMovement
Description

    function GMR.ResetDistanceMovement()
ResetDungeon
Description

    function GMR.ResetDungeon(delay)
ResetObjectIteration
Description

    function GMR.ResetObjectIteration()
ResetPathHandling
Description

    function GMR.ResetPathHandling()
ResetPointSystem
Description

    function GMR.ResetPointSystem()
ResetProfile
Description

    function GMR.ResetProfile()
ResetProfileCenters
Description

    function GMR.ResetProfileCenters()
ResetQuester
Description

    function GMR.ResetQuester()
ResetRequestPositionTimer
Description

    function GMR.ResetRequestPositionTimer()
ResetSafePosition
Description

    function GMR.ResetSafePosition()
ResetSetObject
Description

    function GMR.ResetSetObject()
ResetVendorMode
Description

    function GMR.ResetVendorMode()
ResetVendorMount
Description

    function GMR.ResetVendorMount()
RestoreUI
Description

    function GMR.RestoreUI()
ResurrectPartyMember
Description

    function GMR.ResurrectPartyMember()
Revive
Description

    function GMR.Revive()
RunEncryptedScript
Description

    function GMR.RunEncryptedScript(cipher)
SaveDungeonTimer
Description

    function GMR.SaveDungeonTimer()
SaveObject
Description

    function GMR.SaveObject(name)
SavePosition
Description

    function GMR.SavePosition()
SaveVariable
Description

    -- @arg name: ?
    -- @arg folder: ?
    -- @arg str: ?
    -- @arg append: ?
    function GMR.SaveVariable(name, folder, str, append)
ScanObjects
Description

    function GMR.ScanObjects()
SecurityHandler
Description

    function GMR.SecurityHandler()
SelectBattlegroundRole
Description

    function GMR.SelectBattlegroundRole()
SelectGossipOption
Description

    function GMR.SelectGossipOption(index)
SelectOption
Description

    -- @arg questType: ?
    -- @arg i: ?
    function GMR.SelectOption(questType, i)
SendBlizzardMessage
Description

    -- @arg gm: ?
    -- @arg msg: ?
    function GMR.SendBlizzardMessage(gm, msg)
SendDiscordMessage
Description

    -- @arg msg: ?
    -- @arg webhook: ?
    function GMR.SendDiscordMessage(msg, webhook)
SendNotification
Description

    -- @arg msg: ?
    -- @arg key: ?
    function GMR.SendNotification(msg, key)
SendPartyModeMessage
Description

    function GMR.SendPartyModeMessage(msg)
SendRemoteData
Description

    function GMR.SendRemoteData()
SendRequest
Description

    -- @arg url: ?
    -- @arg path: ?
    -- @arg isHttps: ?
    -- @arg error: ?
    -- @arg success: ?
    function GMR.SendRequest(url, path, isHttps, error, success)
SendRequestAndThen
Description

    -- @arg url: ?
    -- @arg https: ?
    -- @arg callback: ?
    function GMR.SendRequestAndThen(url, https, callback)
SendRocketChatMessage
Description

    -- @arg msg: ?
    -- @arg url: ?
    function GMR.SendRocketChatMessage(msg, url)
SetAssistUnit
Description

    function GMR.SetAssistUnit(name)
SetAutoBlacklist
Description

    function GMR.SetAutoBlacklist(t)
SetCastingDelay
Description

    function GMR.SetCastingDelay()
SetCentralIndex
Description

    function GMR.SetCentralIndex(index)
SetChecked
Description

    -- @arg var: ?
    -- @arg boolean: ?
    function GMR.SetChecked(var, boolean)
SetCombatRange
Description

    function GMR.SetCombatRange(value)
SetCombopointDropdownValue
Description

    -- @arg dropdown: ?
    -- @arg value: ?
    function GMR.SetCombopointDropdownValue(dropdown, value)
SetConditionDropdownValue
Description

    -- @arg dropdown: ?
    -- @arg value: ?
    function GMR.SetConditionDropdownValue(dropdown, value)
SetDelay
Description

    -- @arg var: ?
    -- @arg delay: ?
    function GMR.SetDelay(var, delay)
SetDiscoverFlightmasters
Description

    function GMR.SetDiscoverFlightmasters(bool)
SetItemMaxCount
Description

    -- @arg id: ?
    -- @arg count: ?
    function GMR.SetItemMaxCount(id, count)
SetKeepRunning
Description

    function GMR.SetKeepRunning(bool)
SetMaximumLevel
Description

    function GMR.SetMaximumLevel(value)
SetMinimumLevel
Description

    function GMR.SetMinimumLevel(value)
SetMode
Description

    function GMR.SetMode(mode)
SetNumericDropdownValue
Description

    -- @arg dropdown: ?
    -- @arg value: ?
    function GMR.SetNumericDropdownValue(dropdown, value)
SetPercentDropdownValue
Description

    -- @arg dropdown: ?
    -- @arg value: ?
    function GMR.SetPercentDropdownValue(dropdown, value)
SetQuestNpcInteractRange
Description

    -- @arg id: ?
    -- @arg range: ?
    function GMR.SetQuestNpcInteractRange(id, range)
SetQuestingState
Description

    function GMR.SetQuestingState(x)
SetScanRadius
Description

    function GMR.SetScanRadius(value)
SetSelectedSpecializationValue
Description

    function GMR.SetSelectedSpecializationValue(value)
SetShardDropdownValue
Description

    -- @arg dropdown: ?
    -- @arg value: ?
    function GMR.SetShardDropdownValue(dropdown, value)
SetUnitDropdownValue
Description

    -- @arg dropdown: ?
    -- @arg value: ?
    function GMR.SetUnitDropdownValue(dropdown, value)
SetVendorMode
Description

    function GMR.SetVendorMode(mode)
SetWeaponDropdownValue
Description

    -- @arg dropdown: ?
    -- @arg value: ?
    function GMR.SetWeaponDropdownValue(dropdown, value)
Shapeshift
Description

    function GMR.Shapeshift(type)
ShutdownTimerHandler
Description

    function GMR.ShutdownTimerHandler()
SkipTurnIn
Description

    function GMR.SkipTurnIn(bool)
SmartBlacklist
Description

    function GMR.SmartBlacklist()
SoulshardExists
Description

    function GMR.SoulshardExists()
SoulstoneExists
Description

    function GMR.SoulstoneExists()
StandUp
Description

    function GMR.StandUp()
StartQuest
Description

    -- @arg objectName: ?
    -- @arg newFormat: ?
    function GMR.StartQuest(objectName, newFormat)
Stop
Description

    function GMR.Stop()
StopMoving
Description

    function GMR.StopMoving(urgency)
StopWandCast
Description

    -- @arg spell: ?
    -- @arg unit: ?
    function GMR.StopWandCast(spell, unit)
SwitchFishingWeapons
Description

    function GMR.SwitchFishingWeapons()
ManaTombs
Description

    function GMR.Tables.PickPocket.Handler.ManaTombs(self)
TargetObject
Description

    function GMR.TargetObject(object)
TargetTrainer
Description

    function GMR.TargetTrainer(id)
TempBlacklistSetNode
Description

    function GMR.TempBlacklistSetNode(radius)
TimerExecution
Description

    function GMR.TimerExecution(x)
ToggleMovement
Description

    function GMR.ToggleMovement(movementType)
TrackPlayerPosition
Description

    function GMR.TrackPlayerPosition()
Trade
Description

    function GMR.Trade(unit)
TradeGoods
Description

    function GMR.TradeGoods()
Translate
Description

    function GMR.Translate(word)
UnitCanHeal
Description

    function GMR.UnitCanHeal(unit)
UnitCastingTime
Description

    -- @arg unit: ?
    -- @arg timeCast: ?
    function GMR.UnitCastingTime(unit, timeCast)
UnitHasPaladinAura
Description

    function GMR.UnitHasPaladinAura(unit)
UnitHasPaladinBuff
Description

    function GMR.UnitHasPaladinBuff(unit)
UnitHasScrollBuff
Description

    -- @arg unit: ?
    -- @arg scrollType: ?
    function GMR.UnitHasScrollBuff(unit, scrollType)
UnitIsAttackable
Description

    function GMR.UnitIsAttackable(unit)
Unshift
Description

    function GMR.Unshift()
Unstuck
Description

    function GMR.Unstuck(self)
UnstuckHandler
Description

    function GMR.UnstuckHandler()
UnstuckPathHandler
Description

    function GMR.UnstuckPathHandler()
UpdateAutoGear
Description

    function GMR.UpdateAutoGear()
UpdateBags
Description

    function GMR.UpdateBags()
UpdateCentralIndex
Description

    function GMR.UpdateCentralIndex()
UpdateCircleAroundCursor
Description

    function GMR.UpdateCircleAroundCursor()
UpdateCombatRange
Description

    function GMR.UpdateCombatRange()
UpdateDiscordWebhook
Description

    function GMR.UpdateDiscordWebhook()
UpdateDungeonTimers
Description

    function GMR.UpdateDungeonTimers()
UpdateFishingItems
Description

    function GMR.UpdateFishingItems()
UpdateFlightmasterTable
Description

    function GMR.UpdateFlightmasterTable()
UpdateGryphonMaster
Description

    -- @arg nodeX: ?
    -- @arg nodeY: ?
    function GMR.UpdateGryphonMaster(nodeX, nodeY)
UpdateGryphonMasters
Description

    function GMR.UpdateGryphonMasters()
UpdateInformation
Description

    function GMR.UpdateInformation()
UpdateLocalProfiles
Description

    function GMR.UpdateLocalProfiles()
UpdateMailingData
Description

    function GMR.UpdateMailingData()
UpdateMassLooting
Description

    function GMR.UpdateMassLooting()
UpdateMeshDestination
Description

    function GMR.UpdateMeshDestination()
UpdateMounts
Description

    function GMR.UpdateMounts()
UpdateNextQuester
Description

    function GMR.UpdateNextQuester()
UpdatePartyConnections
Description

    function GMR.UpdatePartyConnections()
UpdatePartyCorpsePosition
Description

    function GMR.UpdatePartyCorpsePosition()
UpdatePetDenied
Description

    function GMR.UpdatePetDenied()
UpdatePushoverKey
Description

    function GMR.UpdatePushoverKey()
UpdateQuestButtonIndex
Description

    function GMR.UpdateQuestButtonIndex()
UpdateQuestingFile
Description

    function GMR.UpdateQuestingFile()
UpdateQuestingIndex
Description

    function GMR.UpdateQuestingIndex(a)
UpdateSavedEnemy
Description

    function GMR.UpdateSavedEnemy()
UpdateSavedProfile
Description

    function GMR.UpdateSavedProfile(profileName)
UpdateSavedProfileCreator
Description

    function GMR.UpdateSavedProfileCreator(creator)
UpdateSavedProfileFolder
Description

    function GMR.UpdateSavedProfileFolder(folder)
UpdateSavedProfileIndex
Description

    function GMR.UpdateSavedProfileIndex(index)
UpdateSavedProfileType
Description

    function GMR.UpdateSavedProfileType()
UpdateSavedQuester
Description

    function GMR.UpdateSavedQuester(quester)
UpdateTalents
Description

    function GMR.UpdateTalents()
UpdateTempBlacklist
Description

    function GMR.UpdateTempBlacklist()
UpdateVendorMounts
Description

    function GMR.UpdateVendorMounts()
UpdateWoWVisionToken
Description

    function GMR.UpdateWoWVisionToken()
Use
Description

    -- @arg item: ?
    -- @arg unit: ?
    function GMR.Use(item, unit)
UseWand
Description

    function GMR.UseWand(unit)
ValidateProfiles
Description

    function GMR.ValidateProfiles()
VendorPathHandler
Description

    -- @arg vendorType: ?
    -- @arg direction: ?
    function GMR.VendorPathHandler(vendorType, direction)
Visibility
Description

    function GMR.Visibility(state)
WeaponMissingEnchant
Description

    function GMR.WeaponMissingEnchant(weapon)