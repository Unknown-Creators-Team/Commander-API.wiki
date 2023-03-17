## Changed module `@minecraft/server-gametest@1.0.0-beta` 
- Changed class `SculkSpreader`
    - Changed function `addCursorsWithOffset`
      - Changed argument `offset` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `offset: minecraftserver.Vector3`
        - Old Signature: `offset: minecraftserver.BlockLocation`
    - Changed function `getCursorPosition`
      - Changed return type from `minecraftserver.BlockLocation` (throws exceptions) to `minecraftserver.Vector3` (throws exceptions)
- Changed class `SimulatedPlayer`
    - Removed property `dimension`
    - Removed property `headLocation`
    - Removed property `id`
    - Removed property `isSneaking`
    - Removed property `level`
    - Removed property `location`
    - Removed property `name`
    - Removed property `nameTag`
    - Removed property `onScreenDisplay`
    - Removed property `rotation`
    - Removed property `scoreboard`
    - Removed property `selectedSlot`
    - Removed property `target`
    - Removed property `totalXpNeededForNextLevel`
    - Removed property `typeId`
    - Removed property `velocity`
    - Removed property `viewDirection`
    - Removed property `xpEarnedAtCurrentLevel`
    - Removed function `addEffect`
    - Removed function `addExperience`
    - Removed function `addLevels`
    - Removed function `addTag`
    - Removed function `applyDamage`
    - Changed function `breakBlock`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Removed function `extinguishFire`
    - Removed function `getBlockFromViewDirection`
    - Removed function `getComponent`
    - Removed function `getComponents`
    - Removed function `getDynamicProperty`
    - Removed function `getEffect`
    - Removed function `getEffects`
    - Removed function `getEntitiesFromViewDirection`
    - Removed function `getItemCooldown`
    - Removed function `getTags`
    - Removed function `getTotalXp`
    - Removed function `hasComponent`
    - Removed function `hasTag`
    - Changed function `interactWithBlock`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Removed function `isOp`
    - Removed function `kill`
    - Changed function `lookAtBlock`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `lookAtLocation`
      - Changed argument `location` type from `minecraftserver.Location` to `minecraftserver.Vector3`
        - New Signature: `location: minecraftserver.Vector3`
        - Old Signature: `location: minecraftserver.Location`
    - Changed function `moveToBlock`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `moveToLocation`
      - Changed argument `location` type from `minecraftserver.Location` to `minecraftserver.Vector3`
        - New Signature: `location: minecraftserver.Vector3`
        - Old Signature: `location: minecraftserver.Location`
    - Changed function `navigateToBlock`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `navigateToLocation`
      - Changed argument `location` type from `minecraftserver.Location` to `minecraftserver.Vector3`
        - New Signature: `location: minecraftserver.Vector3`
        - Old Signature: `location: minecraftserver.Location`
    - Changed function `navigateToLocations`
      - Changed argument `locations` type from `minecraftserver.Location[]` to `minecraftserver.Vector3[]`
        - New Signature: `locations: minecraftserver.Vector3[]`
        - Old Signature: `locations: minecraftserver.Location[]`
    - Removed function `playSound`
    - Removed function `postClientMessage`
    - Removed function `removeDynamicProperty`
    - Removed function `removeTag`
    - Removed function `resetLevel`
    - Removed function `runCommandAsync`
    - Removed function `setDynamicProperty`
    - Removed function `setOnFire`
    - Removed function `setOp`
    - Removed function `setRotation`
    - Removed function `setVelocity`
    - Removed function `startItemCooldown`
    - Removed function `teleport`
    - Removed function `teleportFacing`
    - Removed function `tell`
    - Removed function `triggerEvent`
    - Changed function `useItemInSlotOnBlock`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `useItemOnBlock`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
- Changed class `Test`
    - Changed function `assertBlockPresent`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `assertBlockState`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `assertCanReachLocation`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `assertContainerContains`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `assertContainerEmpty`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `assertEntityHasArmor`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `assertEntityHasComponent`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `assertEntityInstancePresent`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `assertEntityPresent`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `assertEntityState`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `assertEntityTouching`
      - Changed argument `location` type from `minecraftserver.Location` to `minecraftserver.Vector3`
        - New Signature: `location: minecraftserver.Vector3`
        - Old Signature: `location: minecraftserver.Location`
    - Changed function `assertIsWaterlogged`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `assertItemEntityCountIs`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `assertItemEntityPresent`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `assertRedstonePower`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `destroyBlock`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `getBlock`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `getFenceConnectivity`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `getSculkSpreader`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `pressButton`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `pullLever`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `pulseRedstone`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `relativeBlockLocation`
      - Changed return type from `minecraftserver.BlockLocation` (throws exceptions) to `minecraftserver.Vector3` (throws exceptions)
    - Changed function `relativeLocation`
      - Changed return type from `minecraftserver.Location` (throws exceptions) to `minecraftserver.Vector3` (throws exceptions)
    - Changed function `setBlockPermutation`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `setBlockType`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `setFluidContainer`
      - Changed argument `location` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `location: minecraftserver.Vector3`
        - Old Signature: `location: minecraftserver.BlockLocation`
    - Changed function `spawn`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `spawnAtLocation`
      - Changed argument `location` type from `minecraftserver.Location` to `minecraftserver.Vector3`
        - New Signature: `location: minecraftserver.Vector3`
        - Old Signature: `location: minecraftserver.Location`
    - Changed function `spawnItem`
      - Changed argument `location` type from `minecraftserver.Location` to `minecraftserver.Vector3`
        - New Signature: `location: minecraftserver.Vector3`
        - Old Signature: `location: minecraftserver.Location`
    - Changed function `spawnSimulatedPlayer`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `spawnWithoutBehaviors`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `spawnWithoutBehaviorsAtLocation`
      - Changed argument `location` type from `minecraftserver.Location` to `minecraftserver.Vector3`
        - New Signature: `location: minecraftserver.Vector3`
        - Old Signature: `location: minecraftserver.Location`
    - Changed function `spreadFromFaceTowardDirection`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `succeedWhenBlockPresent`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `succeedWhenEntityHasComponent`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `succeedWhenEntityPresent`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `triggerInternalBlockEvent`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `walkTo`
      - Changed argument `blockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `blockLocation: minecraftserver.Vector3`
        - Old Signature: `blockLocation: minecraftserver.BlockLocation`
    - Changed function `walkToLocation`
      - Changed argument `location` type from `minecraftserver.Location` to `minecraftserver.Vector3`
        - New Signature: `location: minecraftserver.Vector3`
        - Old Signature: `location: minecraftserver.Location`
    - Changed function `worldBlockLocation`
      - Changed return type from `minecraftserver.BlockLocation` (throws exceptions) to `minecraftserver.Vector3` (throws exceptions)
      - Changed argument `relativeBlockLocation` type from `minecraftserver.BlockLocation` to `minecraftserver.Vector3`
        - New Signature: `relativeBlockLocation: minecraftserver.Vector3`
        - Old Signature: `relativeBlockLocation: minecraftserver.BlockLocation`
    - Changed function `worldLocation`
      - Changed return type from `minecraftserver.Location` (throws exceptions) to `minecraftserver.Vector3` (throws exceptions)
## Changed module `@minecraft/server@1.1.0-beta` 
- Changed class `BeforeChatEvent`
    - Removed property `targets`
    - Added function `getTargets`
      ```
      getTargets(): Player[]      
      ```
    - Added function `setTargets`
      ```
      setTargets(players: Player[]): void      
      ```
- Changed class `BeforeDataDrivenEntityTriggerEvent`
    - Removed property `modifiers`
    - Added function `getModifiers`
      ```
      getModifiers(): DefinitionModifier[]      
      ```
    - Added function `setModifiers`
      ```
      setModifiers(modifiers: DefinitionModifier[]): void      
      ```
- Changed class `BeforeExplosionEvent`
    - Changed type for `impactedBlocks` from `BlockLocation[]` to `Vector3[]`
      - New Signature: `impactedBlocks: Vector3[]`
      - Old Signature: `impactedBlocks: BlockLocation[]`
- Changed class `BeforeItemUseOnEvent`
    - Changed type for `blockLocation` from `BlockLocation` to `Vector3`
      - New Signature: `blockLocation: Vector3`
      - Old Signature: `blockLocation: BlockLocation`
- Changed class `Block`
    - Changed type for `location` from `BlockLocation` to `Vector3` (throws exceptions)
      - New Signature: `location: Vector3`
      - Old Signature: `location: BlockLocation`
    - Added function `isAir`
      ```
      isAir(): boolean      
      ```
    - Added function `isLiquid`
      ```
      isLiquid(): boolean      
      ```
    - Added function `isSolid`
      ```
      isSolid(): boolean      
      ```
- Removed class `BlockHitInformation`
- Changed class `BlockInventoryComponent`
    - Changed type for `location` from `BlockLocation` to `Vector3`
      - New Signature: `location: Vector3`
      - Old Signature: `location: BlockLocation`
- Changed class `BlockLavaContainerComponent`
    - Changed type for `location` from `BlockLocation` to `Vector3`
      - New Signature: `location: Vector3`
      - Old Signature: `location: BlockLocation`
- Removed class `BlockLocation`
- Changed class `BlockPistonComponent`
    - Changed type for `attachedBlocks` from `BlockLocation[]` (throws exceptions) to `Vector3[]` (throws exceptions)
      - New Signature: `attachedBlocks: Vector3[]`
      - Old Signature: `attachedBlocks: BlockLocation[]`
    - Changed type for `location` from `BlockLocation` to `Vector3`
      - New Signature: `location: Vector3`
      - Old Signature: `location: BlockLocation`
- Changed class `BlockPotionContainerComponent`
    - Changed type for `location` from `BlockLocation` to `Vector3`
      - New Signature: `location: Vector3`
      - Old Signature: `location: BlockLocation`
- Changed class `BlockRecordPlayerComponent`
    - Changed type for `location` from `BlockLocation` to `Vector3`
      - New Signature: `location: Vector3`
      - Old Signature: `location: BlockLocation`
- Changed class `BlockSignComponent`
    - Changed type for `location` from `BlockLocation` to `Vector3`
      - New Signature: `location: Vector3`
      - Old Signature: `location: BlockLocation`
- Changed class `BlockSnowContainerComponent`
    - Changed type for `location` from `BlockLocation` to `Vector3`
      - New Signature: `location: Vector3`
      - Old Signature: `location: BlockLocation`
- Changed class `BlockWaterContainerComponent`
    - Removed property `customColor`
    - Changed type for `location` from `BlockLocation` to `Vector3`
      - New Signature: `location: Vector3`
      - Old Signature: `location: BlockLocation`
    - Added function `getCustomColor`
      ```
      getCustomColor(): Color      
      ```
    - Added function `setCustomColor`
      ```
      setCustomColor(color: Color): void      
      ```
- Changed class `BoolBlockProperty`
    - Removed property `validValues`
    - Added function `getValidValues`
      ```
      getValidValues(): boolean[]      
      ```
- Changed class `ChatEvent`
    - Removed property `targets`
    - Added function `getTargets`
      ```
      getTargets(): Player[]      
      ```
- Removed class `Color`
- Changed class `ContainerSlot`
    - Added function `clearLore`
      ```
      clearLore(): void      
      ```
    - Changed function `getLore`
      - Changed return type from `string[]` (throws exceptions) to `string[]` (throws exceptions)
    - Changed function `setLore`
      - Changed argument `loreList` type from `string[]` to `string[]`
        - New Signature: `loreList?: string[]`
        - Old Signature: `loreList: string[]`
- Changed class `DataDrivenEntityTriggerEvent`
    - Removed property `modifiers`
    - Added function `getModifiers`
      ```
      getModifiers(): DefinitionModifier[]      
      ```
- Changed class `DefinitionModifier`
    - Removed property `componentGroupsToAdd`
    - Removed property `componentGroupsToRemove`
    - Removed property `triggers`
    - Added function `getComponentGroupsToAdd`
      ```
      getComponentGroupsToAdd(): string[]      
      ```
    - Added function `getComponentGroupsToRemove`
      ```
      getComponentGroupsToRemove(): string[]      
      ```
    - Added function `getTriggers`
      ```
      getTriggers(): Trigger[]      
      ```
    - Added function `setComponentGroupsToAdd`
      ```
      setComponentGroupsToAdd(newGroups: string[]): void      
      ```
    - Added function `setComponentGroupsToRemove`
      ```
      setComponentGroupsToRemove(removedGroups: string[]): void      
      ```
    - Added function `setTriggers`
      ```
      setTriggers(newTriggers: Trigger[]): void      
      ```
- Changed class `Dimension`
    - Changed function `createExplosion`
      - Changed argument `location` type from `Location` to `Vector3`
        - New Signature: `location: Vector3`
        - Old Signature: `location: Location`
    - Changed function `fillBlocks`
      - Changed argument `begin` type from `BlockLocation` to `Vector3`
        - New Signature: `begin: Vector3, `
        - Old Signature: `begin: BlockLocation, `
      - Changed argument `end` type from `BlockLocation` to `Vector3`
        - New Signature: `end: Vector3`
        - Old Signature: `end: BlockLocation`
    - Changed function `getBlock`
      - Changed argument `location` type from `BlockLocation` to `Vector3`
        - New Signature: `location: Vector3`
        - Old Signature: `location: BlockLocation`
    - Changed function `getBlockFromRay`
      - Changed argument `location` type from `Location` to `Vector3`
        - New Signature: `location: Vector3, `
        - Old Signature: `location: Location, `
      - Changed argument `direction` type from `Vector` to `Vector3`
        - New Signature: `direction: Vector3`
        - Old Signature: `direction: Vector`
    - Changed function `getEntitiesAtBlockLocation`
      - Changed argument `location` type from `BlockLocation` to `Vector3`
        - New Signature: `location: Vector3`
        - Old Signature: `location: BlockLocation`
    - Changed function `getEntitiesFromRay`
      - Changed argument `location` type from `Location` to `Vector3`
        - New Signature: `location: Vector3, `
        - Old Signature: `location: Location, `
      - Changed argument `direction` type from `Vector` to `Vector3`
        - New Signature: `direction: Vector3`
        - Old Signature: `direction: Vector`
    - Changed function `spawnEntity`
      - Changed argument `location` type from `BlockLocation | Location` to `Vector3`
        - New Signature: `location: Vector3`
        - Old Signature: `location: BlockLocation | Location`
    - Changed function `spawnItem`
      - Changed argument `location` type from `BlockLocation | Location` to `Vector3`
        - New Signature: `location: Vector3`
        - Old Signature: `location: BlockLocation | Location`
    - Changed function `spawnParticle`
      - Changed argument `location` type from `Location` to `Vector3`
        - New Signature: `location: Vector3`
        - Old Signature: `location: Location`
- Changed class `DirectionBlockProperty`
    - Removed property `validValues`
    - Added function `getValidValues`
      ```
      getValidValues(): Direction[]      
      ```
- Changed class `Entity`
    - Changed type for `headLocation` from `Location` (throws exceptions) to `Vector3` (throws exceptions)
      - New Signature: `headLocation: Vector3`
      - Old Signature: `headLocation: Location`
    - Removed property `rotation`
    - Removed property `velocity`
    - Removed property `viewDirection`
    - Added function `getRotation`
      ```
      getRotation(): XYRotation      
      ```
    - Added function `getVelocity`
      ```
      getVelocity(): Vector3      
      ```
    - Added function `getViewDirection`
      ```
      getViewDirection(): Vector3      
      ```
- Changed class `EntityAgeableComponent`
    - Removed property `dropItems`
    - Removed property `feedItems`
    - Added function `getDropItems`
      ```
      getDropItems(): string[]      
      ```
    - Added function `getFeedItems`
      ```
      getFeedItems(): EntityDefinitionFeedItem[]      
      ```
- Changed class `EntityBreathableComponent`
    - Removed property `breatheBlocks`
    - Removed property `nonBreatheBlocks`
    - Added function `getBreatheBlocks`
      ```
      getBreatheBlocks(): BlockPermutation[]      
      ```
    - Added function `getNonBreatheBlocks`
      ```
      getNonBreatheBlocks(): BlockPermutation[]      
      ```
- Added class `EntityDieEvent`
  ```
  export class EntityDieEvent {
    protected constructor();
    readonly damageSource: EntityDamageSource;
    readonly deadEntity: Entity;
  }
  ```
- Added class `EntityDieEventSignal`
  ```
  export class EntityDieEventSignal {
    protected constructor();
    subscribe(callback: (arg: EntityDieEvent) => void, options?: EntityEventOptions): (arg: EntityDieEvent) => void;
    unsubscribe(callback: (arg: EntityDieEvent) => void): void;
  }
  ```
- Changed class `EntityHealableComponent`
    - Removed property `items`
    - Added function `getFeedItems`
      ```
      getFeedItems(): FeedItem[]      
      ```
- Removed class `EntityHitInformation`
- Changed class `EntityRideableComponent`
    - Removed property `familyTypes`
    - Removed property `seats`
    - Added function `getFamilyTypes`
      ```
      getFamilyTypes(): string[]      
      ```
    - Added function `getSeats`
      ```
      getSeats(): Seat[]      
      ```
- Changed class `EntityTameableComponent`
    - Removed property `tameItems`
    - Added function `getTameItems`
      ```
      getTameItems(): string[]      
      ```
- Changed class `Events`
    - Added property `entityDie`
      ```
      readonly entityDie: EntityDieEventSignal
      ```
    - Changed read-only flag for `projectileHit` from `false` to `true`
    - Removed property `tick`
- Changed class `ExplosionEvent`
    - Changed type for `impactedBlocks` from `BlockLocation[]` to `Vector3[]`
      - New Signature: `impactedBlocks: Vector3[]`
      - Old Signature: `impactedBlocks: BlockLocation[]`
- Changed class `FeedItem`
    - Removed property `effects`
    - Added function `getEffects`
      ```
      getEffects(): FeedItemEffect[]      
      ```
- Changed class `IntBlockProperty`
    - Removed property `validValues`
    - Added function `getValidValues`
      ```
      getValidValues(): number[]      
      ```
- Changed class `ItemDurabilityComponent`
    - Removed property `damageRange`
    - Added function `getDamageRange`
      ```
      getDamageRange(): NumberRange      
      ```
- Changed class `ItemStack`
    - Added function `clearLore`
      ```
      clearLore(): void      
      ```
    - Changed function `setLore`
      - Changed argument `loreList` type from `string[]` to `string[]`
        - New Signature: `loreList?: string[]`
        - Old Signature: `loreList: string[]`
- Changed class `ItemStartUseOnEvent`
    - Changed type for `blockLocation` from `BlockLocation` to `Vector3`
      - New Signature: `blockLocation: Vector3`
      - Old Signature: `blockLocation: BlockLocation`
    - Changed type for `buildBlockLocation` from `BlockLocation` to `Vector3`
      - New Signature: `buildBlockLocation: Vector3`
      - Old Signature: `buildBlockLocation: BlockLocation`
- Changed class `ItemStopUseOnEvent`
    - Changed type for `blockLocation` from `BlockLocation` to `Vector3`
      - New Signature: `blockLocation: Vector3`
      - Old Signature: `blockLocation: BlockLocation`
- Changed class `ItemUseOnEvent`
    - Changed type for `blockLocation` from `BlockLocation` to `Vector3`
      - New Signature: `blockLocation: Vector3`
      - Old Signature: `blockLocation: BlockLocation`
- Removed class `Location`
- Changed class `MinecraftBlockTypes`
    - Added constant `blackWool`
      ```
      static readonly blackWool: BlockType
      ```
    - Added constant `blueWool`
      ```
      static readonly blueWool: BlockType
      ```
    - Added constant `brownWool`
      ```
      static readonly brownWool: BlockType
      ```
    - Added constant `cyanWool`
      ```
      static readonly cyanWool: BlockType
      ```
    - Added constant `grayWool`
      ```
      static readonly grayWool: BlockType
      ```
    - Added constant `greenWool`
      ```
      static readonly greenWool: BlockType
      ```
    - Added constant `lightBlueWool`
      ```
      static readonly lightBlueWool: BlockType
      ```
    - Added constant `lightGrayWool`
      ```
      static readonly lightGrayWool: BlockType
      ```
    - Added constant `limeWool`
      ```
      static readonly limeWool: BlockType
      ```
    - Added constant `magentaWool`
      ```
      static readonly magentaWool: BlockType
      ```
    - Added constant `orangeWool`
      ```
      static readonly orangeWool: BlockType
      ```
    - Added constant `pinkWool`
      ```
      static readonly pinkWool: BlockType
      ```
    - Added constant `purpleWool`
      ```
      static readonly purpleWool: BlockType
      ```
    - Added constant `redWool`
      ```
      static readonly redWool: BlockType
      ```
    - Added constant `whiteWool`
      ```
      static readonly whiteWool: BlockType
      ```
    - Removed constant `wool`
    - Added constant `yellowWool`
      ```
      static readonly yellowWool: BlockType
      ```
- Changed class `MinecraftItemTypes`
    - Added constant `blackWool`
      ```
      static readonly blackWool: ItemType
      ```
    - Added constant `blueWool`
      ```
      static readonly blueWool: ItemType
      ```
    - Added constant `brownWool`
      ```
      static readonly brownWool: ItemType
      ```
    - Added constant `cyanWool`
      ```
      static readonly cyanWool: ItemType
      ```
    - Added constant `grayWool`
      ```
      static readonly grayWool: ItemType
      ```
    - Added constant `greenWool`
      ```
      static readonly greenWool: ItemType
      ```
    - Added constant `lightBlueWool`
      ```
      static readonly lightBlueWool: ItemType
      ```
    - Added constant `lightGrayWool`
      ```
      static readonly lightGrayWool: ItemType
      ```
    - Added constant `limeWool`
      ```
      static readonly limeWool: ItemType
      ```
    - Added constant `magentaWool`
      ```
      static readonly magentaWool: ItemType
      ```
    - Added constant `orangeWool`
      ```
      static readonly orangeWool: ItemType
      ```
    - Added constant `pinkWool`
      ```
      static readonly pinkWool: ItemType
      ```
    - Added constant `purpleWool`
      ```
      static readonly purpleWool: ItemType
      ```
    - Added constant `redWool`
      ```
      static readonly redWool: ItemType
      ```
    - Added constant `whiteWool`
      ```
      static readonly whiteWool: ItemType
      ```
    - Added constant `yellowWool`
      ```
      static readonly yellowWool: ItemType
      ```
- Changed class `NavigationResult`
    - Changed type for `path` from `BlockLocation[]` to `Vector3[]`
      - New Signature: `path: Vector3[]`
      - Old Signature: `path: BlockLocation[]`
- Removed class `NumberRange`
- Changed class `Player`
    - Changed type for `headLocation` from `Location` (throws exceptions) to `Vector3` (throws exceptions)
      - New Signature: `headLocation: Vector3`
      - Old Signature: `headLocation: Location`
    - Removed property `rotation`
    - Added property `spawnDimension`
      ```
      readonly spawnDimension?: Dimension
      ```
    - Removed property `velocity`
    - Removed property `viewDirection`
    - Added function `clearSpawn`
      ```
      clearSpawn(): void      
      ```
    - Added function `getRotation`
      ```
      getRotation(): XYRotation      
      ```
    - Added function `getSpawnPosition`
      ```
      getSpawnPosition(): Vector3 | undefined      
      ```
    - Added function `getVelocity`
      ```
      getVelocity(): Vector3      
      ```
    - Added function `getViewDirection`
      ```
      getViewDirection(): Vector3      
      ```
    - Added function `sendMessage`
      ```
      sendMessage(message: (RawMessage | string)[] | RawMessage | string): void      
      ```
    - Added function `setSpawn`
      ```
      setSpawn(spawnPosition: Vector3, spawnDimension: Dimension): void      
      ```
    - Removed function `tell`
- Changed class `ProjectileHitEvent`
    - Removed property `blockHit`
    - Removed property `entityHit`
    - Changed type for `location` from `Location` to `Vector3`
      - New Signature: `location: Vector3`
      - Old Signature: `location: Location`
    - Added function `getBlockHit`
      ```
      getBlockHit(): BlockHitInformation | undefined      
      ```
    - Added function `getEntityHit`
      ```
      getEntityHit(): EntityHitInformation | undefined      
      ```
- Changed class `Seat`
    - Changed type for `position` from `Location` to `Vector3`
      - New Signature: `position: Vector3`
      - Old Signature: `position: Location`
- Changed class `StringBlockProperty`
    - Removed property `validValues`
    - Added function `getValidValues`
      ```
      getValidValues(): string[]      
      ```
- Changed class `System`
    - Removed function `clearRunSchedule`
    - Added function `runInterval`
      ```
      runInterval(callback: () => void, tickInterval?: number): number      
      ```
    - Removed function `runSchedule`
    - Added function `runTimeout`
      ```
      runTimeout(callback: () => void, tickDelay?: number): number      
      ```
- Changed class `World`
    - Added function `getDefaultSpawnPosition`
      ```
      getDefaultSpawnPosition(): Vector3      
      ```
    - Removed function `say`
    - Added function `sendMessage`
      ```
      sendMessage(message: (RawMessage | string)[] | RawMessage | string): void      
      ```
    - Added function `setDefaultSpawn`
      ```
      setDefaultSpawn(spawnPosition: Vector3): void      
      ```
- Added interface `BlockHitInformation`
  ```
  export interface BlockHitInformation {
    block: Block;
    face: Direction;
    faceLocationX: number;
    faceLocationY: number;
  }
  ```
- Added interface `Color`
  ```
  export interface Color {
    alpha: number;
    blue: number;
    green: number;
    red: number;
  }
  ```
- Added interface `EntityHitInformation`
  ```
  export interface EntityHitInformation {
    entity: Entity;
  }
  ```
- Changed interface `EntityQueryOptions`
    - Changed type for `location` from `Location` to `Vector3`
      - New Signature: `location?: Vector3`
      - Old Signature: `location?: Location`
- Added interface `NumberRange`
  ```
  export interface NumberRange {
    max: number;
    min: number;
  }
  ```
- Changed interface `RawMessage`
    - Added property `score`
      ```
      score?: RawMessageScore      
      ```
- Added interface `RawMessageScore`
  ```
  export interface RawMessageScore {
    name?: string;
    objective?: string;
  }
  ```
- Changed interface `SoundOptions`
    - Changed type for `location` from `Location` to `Vector3`
      - New Signature: `location?: Vector3`
      - Old Signature: `location?: Location`
