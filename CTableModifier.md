# CTableModifier

Patience and Ordering related modifiers. You have to create `PatienceValues` and `OrderingValues` objects first.

Folder Name: `CTableModifier`

## Properties

### Name (string)

* Used to generate GameDataObject (GDO) ID
* Must NOT overlap with other GDOs defined in your mod

### PatienceValuesName (string)

* Name of PatienceValues object defined in your mod
* See `PatienceValues` folder

### OrderingValuesName (string)

* Name of OrderingValues object defined in your mod
* See `OrderingValues` folder

## Example

```json
{
  "Name": "CMB_CTableModifierExample",
  "PatienceValuesName": "CMB_PatienceValuesExample",
  "OrderingValuesName": "CMB_OrderingValuesExample"
}
```
