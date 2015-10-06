EmailDistribution работает на основе входного CSV файла, с возможностью дальнейшего поиска учетных данных в AD(а можно и без!) и дистрибуции email рассылки по шаблону загружаемого текста с подстановкой собственных тегов.

Существует возможность настройки предопределенных значений и действий в работе средством конфигурационного файла в текущей директории программы. Файл должен иметь имя - configuration.xml

Пример элементов XML файла:

**<?xml version="1.0" encoding="windows-1251" ?>**
**<EmailDistribution Name="Email Distribution" Description="Email Distribution Utility">**
	**<Configuration Configuration="Configuration Units">**
		**<Email>**
			**<SmtpServer>smtp1.go.rshbank.ru</SmtpServer>**
			**<FromAdress>PashkovKM@RSHB.ru</FromAdress>**
			**<DisplayName>Pashkov Kirill</DisplayName>	**
			**<Subject>Weekly Announce</Subject>**
			**<Priority>Normal</Priority>			**
		**</Email>**
		**<ADFilter ADFilter="AD search patterns for user accounts lookup">**
			**<Filter>DisplayName</Filter>**
			**<Filter>DistinguishedName</Filter>**
			**<Filter>SamAccountName</Filter>**
			**<Filter>SID</Filter>**
			**<Filter>mail</Filter>**
			**<Filter>EmailAddress</Filter>**
		**</ADFilter>**
		**<PatternTag PatternTag="Tag patterns for text transformation">**
			**<Tag>{FALSE}</Tag>**
			**<Tag>{PERSON}</Tag>**
			**<Tag>{ADRESS}</Tag>**
			**<Tag>{EMAIL}</Tag>**
			**<Tag>{ID}</Tag>**
			**<Tag>{SUBJECT}</Tag>**
			**<Tag>{CUSTOM1}</Tag>**
		**</PatternTag>**
		**<Log Log="Logs folder path">**
			**<Path></Path>**
		**</Log>**
		**<ADLookupSkip ADLookupSkip="Force to skip AD user account lookup">**
			**<Enable>False</Enable>**
		**</ADLookupSkip>**
		**<UpdateServer UpdateServer="Hostname or ip adress to be checked for available updates">**
			**<Adress>wgo-it000000601</Adress>**
		**</UpdateServer>	**
	**</Configuration>**
**</EmailDistribution>**