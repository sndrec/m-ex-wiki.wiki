<br>

```c
void OnLoad(GOBJ *fighter_gobj)
```
<br>
<br>

# Description

Called once at the beginning of a match when the fighter is loaded.

<br>
<br>
<br>
  
# Arguments

1. `GOBJ` fighter_gobj

   The fighter object being loaded
<br>
<br>

### Example

Example OnLoad function

```c
void OnLoad(GOBJ *gobj)
{
	// get fighter data
	FighterData *fighter_data = gobj->userdata;

	// copy attributes
	for (int i = 0; i < 0x21; i++)
	{
		fighter_data->special_attributes2[i] = fighter_data->ftData->ext_attr[i];
	}

	// copy pointer to attributes
	fighter_data->special_attributes = fighter_data->special_attributes2;
}
```