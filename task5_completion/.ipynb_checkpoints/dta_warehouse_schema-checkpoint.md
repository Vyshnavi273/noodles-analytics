Noodles Data Warehouse Schema

Overview

Table1: currencysocialenrichment

Field			  Type  Null Key	Default					
token_symboltextYESsocial_power_scoredoubleYEStwitter_scoredoubleYESreddit_scoredoubleYES

Primary Key: None

Relationships: None



Table2: dimcurrency

Field			 Type        Null Key Default	    Extra
CurrencyKeyintNO PRIauto_incrementSymbolvarchar(20)NO UNICurrencyNamevarchar(100)YES BaseCurrencyvarchar(20)YES Websitevarchar(255)YES CirculatingSupplydoubleYES MaxSupplyvarchar(50)YES LoadDatedatetimeYES CURRENT_TIMESTAMPDEFAULT_GENERATED
Primary Key: Currencykey


Table3: dimdate

Field	     Type	     Null key	
DateKeyintNO PRIFullDatedateNO YearintYES QuarterintYES MonthintYES MonthNamevarchar(20)YES WeekintYES DayOfMonthintYES DayOfWeekintYES DayNamevarchar(20)YES IsWeekendtinyintYES 
PrimaryKey: DateKey
Table4: dimplatform

Field			   Type         Null Key Default Extra
PlatformKeyintNO  PRI Null   auto_incrementPlatformNamevarchar(100)NO  UNI NullPlatformDescriptionvarchar(255)YES Null
PrimaryKey:PlatformKey


Table5: factsocialengagement
	
Field		    Type		Null Key Default		    Extra  
EngagementKeyintNOPRI auto_incrementCurrencyKeyintNOMUL DateKeyintNOMUL PlatformKeyintNOMUL PostIdvarchar(255)YES LikesintYES 0RetweetsintYES 0CommentsintYES 0ImpressionsintYES 0EngagementScoredecimal(18,4)YES LoadDatedatetimeYES CURRENT_TIMESTAMPDEFAULT_GENERATED
PrimaryKey: EngagementKey
Relationships: CurrencyKey, DateKey and PlatformKey


