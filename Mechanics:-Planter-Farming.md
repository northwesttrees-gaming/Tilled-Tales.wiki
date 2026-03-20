# Harvesting
Harvesting works by getting 6 values from the block from when the crop is planted.  
1. Crop Amount
2. Crop Drop Min
3. Crop Drop Max
4. Seed Amount
5. Seed Drop Min
6. Seed Drop Max

Once The block NBT is obtained the crop total and seed total are provided the base crop amount and seed amount values.  
  
Then fertilizer is checked, if the block has fertilizer the total variables are overwritten.  
    
Once that is done if there is weeds the crop will be then checked and the new total is applied.  
  
Lastly the drop amount is capped between min and max values keeping  the drops within the dedicated range for the crop.

## First Math.
The first thing that is done is the crop and seed amounts are passed to crop and seed totals using the following math.
```
CropTotal = CropAmount
SeedTotal = SeedAmount
```

## Fertilizer
### Basic Fertilizer
Basic fertilizer provides a boost to the yield using the following math.  
```
CropTotal = (( CropAmount * 2 ) MAX 1 )
SeedTotal = (( SeedAmount * 2 ) MAX 1 )
```
### Premium Fertilizer
Premium fertilizer provides a larger boost to the yield using the following math.  
```
CropTotal = (( CropAmount * 4 ) MAX 1 )
SeedTotal = (( SeedAmount * 4 ) MAX 1 )
```
## Weeds
Weeds have an impact on the yield of crops using the following math.
```
CropTotal = ( CropTotal - (( CropAmount / 2 ) MAX 1 ))
SeedTotal = ( SeedTotal - (( SeedAmount / 2 ) MAX 1 ))
```
## Final Math
The final math caps the crop and seed totals between the min and max values using the following math.
```
CropTotal = ( CropDropMax MIN ( CropTotal MAX CropDropMin ))
SeedTotal = ( SeedDropMax MIN ( SeedTotal MAX SeedDropMin ))
```
Example of how this is used.
```md
# Crop Properties
Crop Min: 2
Crop Max: 8
Seed Min: 1
Seed Max: 4
Crop Amount: 2
Seed Amount: 1

# Start
Crop Total = 2
Seed Total = 1

# Fertilizer
CropTotal = (( CropAmount * 4 ) MAX 1 ) <- `Total is 8`
SeedTotal = (( SeedAmount * 4 ) MAX 1 ) <- `Total is 4`

# Weeds
CropTotal = ( CropTotal - (( CropAmount / 2 ) MAX 1 )) <- `Value is 4`
SeedTotal = ( SeedTotal - (( SeedAmount / 2 ) MAX 1 )) <- `Value is 2`

# Capping
CropTotal = ( CropDropMax MIN ( CropTotal MAX CropDropMin )) <- `Value is 4`
SeedTotal = ( SeedDropMax MIN ( SeedTotal MAX SeedDropMin )) <- `Value is 2`
```