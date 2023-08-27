## Train Category
Describes the type of service, for example Ordinary Passenger or International or Postal. More can be found [here](https://wiki.openraildata.com/index.php?title=CIF_Codes)

Methods
- `function` parse(data)\
	&nbsp&nbspParameter: `String` data (data is copied highlighted text from train category on the OpenRailData wiki (trainCategory.txt in repository))\
	Returns `Object` of train categories\
		`String` code (2 digit code train category)\
		`String` description (describes that category item)\
		`String` type (sub heading the category item is in)
- `function` parseIntoArray(data)\
	Parameter: `String` data is copied highlighted text from train category on the OpenRailData wiki (trainCategory.txt in repository)\
	Returns `Array` of train categories
- `Object` parsed (parsed object of train categories)
- `Object` parsedIntoArray (parsed array of train categories of which each object is same as parse() returns)
- `function` fromCode(code)\
	Parameter: `String` 2 digit code train category\
	`Object` of train categories\
		`String` code (2 digit code train category)\
		`String` description (describes that category item)\
		`String` type (sub heading the category item is in)