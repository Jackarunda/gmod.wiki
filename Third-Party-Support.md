You can add new armor to the JMod armor table using the following method:

`JMod_AdditionalArmorTable = JMod_AdditionalArmorTable or {}

JMod_AdditionalArmorTable["my new piece"]={
	mdl="gewhr",
	def=5,
	dur=10,
	ang=Angle(0,0,0),
	pos=Vector(1,2,3)
}`

Place this in any SHARED file that runs before InitPostEntity (autorun works well) and its contents will be merged with the default jmod armor table.