## BaubleAttributeModifierEvent
Event - [`BaubleAttributeModifierEvent`](https://github.com/Invadermonky/ExpandedEvents/blob/master/src/main/java/com/expandedevents/api/event/BaubleAttributeModifierEvent.java)

<p>
Similar to the <a href=""> <code>ItemAttributeModifierEvent</code></a>, this allows event allows developers to easily add, remove, or modify bauble attribute values. For a direct item implementation of this feature, see <a href="https://github.com/Invadermonky/ExpandedEvents/blob/master/src/main/java/com/expandedevents/api/baubles/IAttributeBauble.java"><code>IAttributeBauble</code></a>.
</p>

---

## Examples
```java
@SubscribeEvent
public static void onBaubleAttribute(BaubleAttributeModifierEvent event) {
    if(ExpandedEvents.isBaublesLoaded) {
        ItemStack stack = event.getItemStack();
        //Adding +6 armor and +6 health to Bauble's Miner's Ring
        if (stack.getItem() instanceof ItemRing && event.getBaubleType() == BaubleType.RING) {
            //Defining a modifier UUID will prevent the modifiers from stacking when equipped.
            // (Max +6.0 armor)
            event.addModifier(SharedMonsterAttributes.ARMOR, new AttributeModifier(
                    ATTRIBUTE_TEST_UUID,
                    "Bauble modifier",
                    6.0,
                    Constants.AttributeModifierOperation.ADD
            ));
            //Not defining a modifier UUID will allow the modifiers to stack with one another.
            // (+6 health per ring)
            event.addModifier(SharedMonsterAttributes.MAX_HEALTH, new AttributeModifier(
                    "Bauble modifier",
                    6.0,
                    Constants.AttributeModifierOperation.ADD
            ));
        }
    }
    }
```