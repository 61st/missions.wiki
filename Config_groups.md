**format:** `{"Group Name",{"Roles"},"Conditions for the group to be shown"`

**Group Name:** The Squad Name that Will show in the group menu
**Roles:** list of roles that are available in the squad, the role name needs to match the class name in the role config
**Conditions:** rule to apply to the group, 

 **example: **`"count playableUnits > 12"` = there has to be more than 12 players on the server for this group to be available 

 **//** is a commit out, any code after `//` for that line will not run

```SQF
class Dynamic_Groups {}
	faction_name = "61st";
	group_setup[] = {
		// {"Outlaw HQ",{"officerpl","ncoplsgt","jfire","engineer","medic","mark"},"true"},
		{"Outlaw 1",{"officerpl","driver1","gunner1"},"true"},
		{"Outlaw 2",{"ncoplsgt","driver2","gunner2"},"true"},
		// {"Outlaw 3",{"ncoplsgt","driver3","gunner3"},"true"},
		// {"Outlaw 4",{"commander4","driver4","gunner4"},"true"},
		{"Outlaw 1-1",{"squadlead11","jfire11","engineer11","teamlead11r","medic11r","dismount11r","dismount11r","dismount11r","teamlead11b","medic11b","dismount11b","dismount11b","dismount11b"},"true"},
		// {"Outlaw 1-2",{"squadlead12","jfire12","engineer12","teamlead12r","medic12r","dismount12r","dismount12r","dismount12r","teamlead12b","medic12b","dismount12b","dismount12b","dismount12b"},"true"},
		// {"Rhino",{"squadleadr","engineer","engineer","engineer","engineer"},"count playableUnits > 12"},
		{"Phoenix 1-1",{"pilot","pilot","crewchief","crewchief","medicp"},"true"},
		{"Phoenix 1-2",{"pilot","pilot","crewchief","crewchief","medicp"},"count playableUnits > 12"},
		{"Recruits",{"Recruit","Recruit","Recruit","Recruit","Recruit","Recruit","Recruit","Recruit","Recruit","Recruit"},"true"},
		{"Students",{"jfires","jfires","jfires","jfires","engineers","engineers","engineers","engineers","medics","medics","medics","medics"},"true"},
		{"Range Control",{"Zeus","Zeus","Cadre","Cadre","Cadre","Cadre"},"true"}
	};
};
```
![](https://github.com/61st/missions/blob/main/data/wiki/2024-06-04_11-38-54.jpg?raw=true)