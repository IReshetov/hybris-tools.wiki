#!/usr/bin/python -tt
filename = 'lynxcore-items.xml'
#filename = 'komuscore-items.xml'
import xml.etree.ElementTree as ET
relations = {
			"oneleft": "|o",
            "manyleft": "}o",
			"oner": "o|",
            "manyr": "o{",
			}
generic_type = {
	"java.lang.Boolean",
	"java.lang.Long",
	"java.util.Date",
	"java.lang.Integer",
	"int",
	"double",
	"java.lang.Double",
	"java.lang.boolean",
	"boolean",
	"localized:java.lang.String",
	"java.lang.String",
	"localized:MediaContainer"
}
#get all custom and ootb classes
customClasses = set()
ootbClasses = set()
tree = ET.parse(filename)
root = tree.findall('.//itemtype')
for child in root:
	if ('generate' in child.attrib):
		if (child.attrib['generate'] == "true"):	
			customClasses.add(child.attrib['code'])
		else:
			ootbClasses.add(child.attrib['code'])
	else:
		customClasses.add(child.attrib['code'])

for child in root:
	if ('extends' in child.attrib):
		if (child.attrib['extends'] not in customClasses and child.attrib['extends'] not in ootbClasses  ):	
			ootbClasses.add(child.attrib['code'])
		else:
			customClasses.add(child.attrib['code'])


#get all ootb classes

#get all classes from relations
customClassesInRelations = set()
ootbClassesInRelations = set()
tree = ET.parse(filename)
root = tree.findall('.//relation')
for child in root:
	source = child.find('.//sourceElement')
	if source not in customClasses and source not in ootbClasses:
		ootbClasses.add(source.attrib['type'])

	target = child.find('.//targetElement')
	if target not in customClasses and target not in ootbClasses:
		ootbClasses.add(target.attrib['type'])

#print(ootbClasses)
#get all classes from collectiontype
tree = ET.parse(filename)
root = tree.findall('.//collectiontype')
collectionsWithcustomClasses = set()
collectionsWithOOTBClassess = set()
for child in root:
	if child.attrib['elementtype'] not in customClasses and child.attrib['elementtype'] not in ootbClasses:
		ootbClasses.add(child.attrib['elementtype'])
		collectionsWithOOTBClassess.add(child.attrib['code'])
for child in root:
	if child.attrib['elementtype'] in customClasses:
		collectionsWithcustomClasses.add(child.attrib['code'])
	collectionsWithOOTBClassess.add(child.attrib['code'])

#get all ootb enums from enumtype
customEnums = set()
ootbEnums= set()
tree = ET.parse(filename)
root = tree.findall('.//enumtype')
for child in root:
	if ('generate' in child.attrib):
		if (child.attrib['generate'] == "true"):	
			customEnums.add(child.attrib['code'])
		else:
			ootbEnums.add(child.attrib['code'])
#get all custom enums from enumtype
#print(ootbEnums)
#get all custom maptype
#get all attributes from classed

tree = ET.parse(filename)
root = tree.findall('.//itemtype')
for child in root:
	attr = child.findall('.//attribute')
	i = 0
	for at in attr:
		if (at.attrib['type'] not in customClasses and at.attrib['type'] not in ootbClasses):
			ootbClasses.add(at.attrib['type'])
		
###
tree = ET.parse(filename)
root = tree.findall('.//relation')
for child in root:
	source = child.find('.//sourceElement')
	sourceType = source.attrib['type']
	sourceCardinalityl = source.attrib['cardinality']+'left'
	sourceCardinality = source.attrib['cardinality']
	targe = child.find('.//targetElement')
	targeType = targe.attrib['type']
	targeCardinalityr = targe.attrib['cardinality']+'r'
	targeCardinality = targe.attrib['cardinality']
	print(sourceType + ' '+relations[sourceCardinalityl]+'--'+relations[targeCardinalityr] + ' '+targeType)
	#print(sourceType + ' "' + sourceCardinality + '" '+relations[sourceCardinalityl]+'--'+relations[targeCardinalityr] + ' "' + targeCardinality+'" '+targeType)

tree = ET.parse(filename)
root = tree.findall('.//itemtype')
customClassesPrinted = set()
ootbClassesPrinted = set()
coreClasses = set()
attData = set()
for child in root:
	#define class color for ootb red - it means we have ootb class customized
	attributesClasses = set ()

	if ('generate' in child.attrib):
		if (child.attrib['generate'] == "false"):
			color ='#red'
			print("class " + child.attrib['code']+' '+color + ' {')
			ootbClassesPrinted.add(child.attrib['code'])
		else:
			color = '#green'
			print("class " + child.attrib['code']+' '+color + ' {')
			customClassesPrinted.add(child.attrib['code'])
	else:
		color = '#green'
		print("class " + child.attrib['code']+' '+color + ' {')
		customClassesPrinted.add(child.attrib['code'])
	attr = child.findall('.//attribute')
	i = 0
	for at in attr:
		attype1=at.attrib['type']
		type1=child.attrib['code']
		attributeString = at.attrib['qualifier'] + ' ' +attype1
		#to-do
		# if attype1 not in generic_type:
		# 	attData.add(type1+'_'+attype1)
		# 	if attype1 in cust9
		# 	omClasses:
		# 		attributeString = 'custom '+	attributeString
		# 	if attype1 in ootbClasses:
		# 		attributeString = 'ootb '+	attributeString
		# else:
		# 	attributeString = 'generic '+	attributeString

		print(attributeString)
		i = i + 1
		if (at.attrib['type'] not in customClassesPrinted and at.attrib['type'] in customClasses):
			customClassesPrinted.add(at.attrib['type'])
		if (at.attrib['type'] not in ootbClassesPrinted and at.attrib['type'] in ootbClasses):
			attributesClasses.add(at.attrib['type'])
			ootbClassesPrinted.add(at.attrib['type'])
	print("}")
	if ('extends' in child.attrib):
		print(child.attrib['extends'] + " <|-down- " + child.attrib['code'] + ": Inheritance")
		if child.attrib['extends'] not in customClassesPrinted and child.attrib['extends'] in customClasses:
			customClassesPrinted.add(child.attrib['extends'])
			print("class " + child.attrib['extends'])
		if (child.attrib['extends'] not in ootbClassesPrinted and child.attrib['extends'] in ootbClasses):
			ootbClassesPrinted.add(child.attrib['extends'])

	
