# Peasant Occupations
The peasant occupations table represents all of the occupations that are possible for a peasant to have. This table requires two columns: Occupation and Equipment. The Occupation column is the name of the occupation; quick and easy. The Equipment column contains all of the starting equipment for that occupation, separated by commas, and has support for a bit more configuration:
* The simplest option is the name of the item as it shows up in the items list (capitalization doesn't need to match).
* Equipment that behaves as another item for mechanical purposes can use notation similar to "Pitchfork (as Trident)". This indicates that the peasant has a pitchfork, but since there is no pitchfork in D&D it is mechanically treated as a trident.
* To account for items that have a comma in the name, such as "Bottle, Glass", the equipment entry supports reversing the order to "Glass Bottle".
* Similar to commas, some items have parentheses in their name. These can be matched literally, by reversing order such as with commas, or reversing order with the word "of". For example the "Acid (Vial)" item can be matched from the equipment list with any of "Acid (Vial)", "Vial Acid", "Vial of Acid".
  * "Acid" is also a valid equipment to match the above example, however that may have unpredictable results in the event of the being multiple items with similar names, such as "Acid (Bottle)".
  * Commas and parenthesis can be combined, such as matching "Rope, Hempen (50 feet)" with "50 feet of Hempen Rope".
* A random item of a given type, for example Adventuring Gear, can be indicated via "[type: Adventuring Gear]".
* A random item of a given subtype, for example Musical Instrument, can be indicated via "[subtype: Musical Instrument]".
* A peasant spell scroll is indicated by "spell scroll with a L from the C spell list".
  * L can be a single level or a range of spell levels, e.g. "cantrip", "1st level spell", "2nd through 3rd level spell".
  * C is the name of the spell list to use, such as "Wizard" or "Druid Arctic Circle". Spell lists are accessible from the Classes list on the sidebar.
* Multiples of an item are supported with leading "[d]" notation where d is and number or dice string. For example "[20] arrow" and "[1d6] Alchemist's Fire".

![Occupations](https://user-images.githubusercontent.com/1416356/206880993-44eadc7a-97f1-45f5-b418-12c39418888c.jpg)
