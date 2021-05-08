# Content of the file

The content of the file is encoded in XML 1.0, the text encoding is UTF-8. The following example shows the content of a file with two *objects* (*"Alberts, Amy E"*, *"Cathedral Corporation"*) joined by a *relation*, and also a *rule* (*"Birthday"*):

~~~xml
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<TO2File>
	<Title>Address book</Title>
	<Description>An example of address book</Description>
	<Author>Maurizio Basaglia</Author>

	<Objects>
		<item>
			<ObjectID>{287CA9DF-31E7-4C98-8218-A50512BB7756}</ObjectID>
			<Name>Alberts, Amy E</Name>
			<Tag>Co-workers, Friends</Tag>
			<Fields>
				<item>
					<FieldName>Address</FieldName>
					<FieldValue>5009 Orange Street, Renton, Washington, 98055, United States</FieldValue>
				</item>
				<item>
					<FieldName>Phone</FieldName>
					<FieldValue>775-555-0164</FieldValue>
				</item>
				<item>
					<FieldName>E-mail address</FieldName>
					<FieldValue>amy.alberts@yahoo.com</FieldValue>
				</item>
				<item>
					<FieldName>Date of birth</FieldName>
					<FieldValue>12/07/1980</FieldValue>
				</item>
			</Fields>
			<Text/>
		</item>

		<item>
			<ObjectID>{E6CCA568-B7C2-49EC-B0EB-19081B2373B1}</ObjectID>
			<Name>Cathedral Corporation</Name>
			<Tag></Tag>
			<Fields>
				<item>
					<FieldName>Address</FieldName>
					<FieldValue>6369 Ellis Street, Redmond, Washington, 98052, United States</FieldValue>
				</item>
				<item>
					<FieldName>Phone</FieldName>
					<FieldValue>125-555-0196</FieldValue>
				</item>
				<item>
					<FieldName>Web site</FieldName>
					<FieldValue>http://www.cathedral-corporation.com</FieldValue>
				</item>
			</Fields>
			<Text/>
		</item>
	</Objects>

	<Relations>
		<item>
			<RelationID>{F499DED0-9064-4548-B793-94C4CDB39477}</RelationID>
			<ObjectID1>{287CA9DF-31E7-4C98-8218-A50512BB7756}</ObjectID1>
			<ObjectID2>{E6CCA568-B7C2-49EC-B0EB-19081B2373B1}</ObjectID2>
			<Role1>European Sales Manager</Role1>
			<Role2>Organization</Role2>
		</item>
	</Relations>

	<Rules>
		<item>
			<Name>Birthday</Name>
			<RuleType>rtRecurrence</RuleType>
			<FieldName>*birth*</FieldName>
			<FieldValue>*</FieldValue>
			<Params>
				<item>
					<ParamName>DateSeparator</ParamName>
					<ParamValue>/</ParamValue>
				</item>
				<item>
					<ParamName>ShortDateFormat</ParamName>
					<ParamValue>MM/dd/yyyy</ParamValue>
				</item>
				<item>
					<ParamName>DaysBefore</ParamName>
					<ParamValue>15</ParamValue>
				</item>
				<item>
					<ParamName>DaysAfter</ParamName>
					<ParamValue>60</ParamValue>
				</item>
				<item>
					<ParamName>Color</ParamName>
					<ParamValue>65535</ParamValue>
				</item>
				<item>
					<ParamName>TextColor</ParamName>
					<ParamValue>0</ParamValue>
				</item>
				<item>
					<ParamName>DisplayMask</ParamName>
					<ParamValue>{fv} ({years} years)</ParamValue>
				</item>
			</Params>
			<Active>True</Active>
		</item>
	</Rules>
</TO2File>
~~~