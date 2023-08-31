## Power Type
Classifies the power type of a train service

Properties
- `Object` object (Contains codes to descriptions used in the Schedule Feed. For example object.D = "Diesel")\
- `Array` array (Each entry contains an object of code and description. Example: { description: "Diesel", code: "D" } )\
- `function` fromCode(code)\
	Parameter: `String` code (1 - 3 digit power stype code)\
	`Object` of train categories\
		`String` code (2 digit code power type code)\
		`String` description (describes that power type)\