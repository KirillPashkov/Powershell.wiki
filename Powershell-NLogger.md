Модуль Logger на основе библиотеки NLog.

Конфигурационный файл для использования модуля. Указываемое имя **nlog.config**, или изменить вручную в теле модуля.
```xml
<?xml version="1.0" encoding="utf-8"?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
	<variable name="TraceLayout" value="${longdate} | ${logger} | ${level:uppercase=true} | ${message}"/> 
	<variable name="DebugLayout" value="${longdate} | ${logger} | ${level:uppercase=true} | ${message}"/> 
	<variable name="InfoLayout" value="${longdate} | ${logger} | ${level:uppercase=true} | ${message}"/> 
	<variable name="WarnLayout" value="${longdate} | ${logger} | ${level:uppercase=true} | ${message}"/> 
	<variable name="ErrorLayout" value="${longdate} | ${logger} | ${level:uppercase=true} | ${message}"/> 
	<variable name="FatalLayout" value="${longdate} | ${logger} | ${level:uppercase=true} | ${message}"/>
	<variable name="LogFilePath" value="c:\NLog\${shortdate}\Logs"/>
        <targets>
	    <target name="coloredConsole" xsi:type="ColoredConsole" useDefaultRowHighlightingRules="false"
	            layout="${longdate} | ${logger} | ${level:uppercase=true} | ${message} ${onexception:EXCEPTION OCCURRED\:${exception:format=type,message,method:maxInnerExceptionLevel=5:innerFormat=shortType,message,method}}">
	            <highlight-row condition="level == LogLevel.Debug" foregroundColor="DarkGray" />
	            <highlight-row condition="level == LogLevel.Info" foregroundColor="Gray" />
	            <highlight-row condition="level == LogLevel.Warn" foregroundColor="Yellow" />
	            <highlight-row condition="level == LogLevel.Error" foregroundColor="Red" />
        	    <highlight-row condition="level == LogLevel.Fatal" foregroundColor="Red" backgroundColor="White" />
	    </target>
	    <target name="fileAsTrace" xsi:type="FilteringWrapper" condition="level==LogLevel.Trace"> 
	      <target xsi:type="File" fileName="${LogFilePath}-All.txt" keepFileOpen="false" encoding="utf-8" lineEnding="CRLF" layout="${TraceLayout}"/> 
	    </target>
	    <target name="fileAsDebug" xsi:type="FilteringWrapper" condition="level==LogLevel.Debug">
	      <target xsi:type="File" fileName="${LogFilePath}-All.txt" keepFileOpen="false" encoding="utf-8" lineEnding="CRLF" layout="${DebugLayout}"/>
	    </target>
	    <target name="fileAsInfo" xsi:type="FilteringWrapper" condition="level==LogLevel.Info"> 
	      <target xsi:type="File" fileName="${LogFilePath}-All.txt" keepFileOpen="false" encoding="utf-8" lineEnding="CRLF" layout="${InfoLayout}"/>
	    </target> 
	    <target name="fileAsWarn" xsi:type="FilteringWrapper" condition="level==LogLevel.Warn">
	      <target xsi:type="File" fileName="${LogFilePath}-All.txt" keepFileOpen="false" encoding="utf-8" lineEnding="CRLF" layout="${WarnLayout}"/>
	    </target> 
	    <target name="fileAsError" xsi:type="FilteringWrapper" condition="level==LogLevel.Error"> 
	     <target xsi:type="File" fileName="${LogFilePath}-All.txt" keepFileOpen="false" encoding="utf-8" lineEnding="CRLF" layout="${ErrorLayout}"/>
	    </target>
	    <target name="fileAsFatal" xsi:type="FilteringWrapper" condition="level==LogLevel.Fatal">
	      <target xsi:type="File" fileName="${LogFilePath}-All.txt" keepFileOpen="false" encoding="utf-8" lineEnding="CRLF" layout="${FatalLayout}"/>
	    </target>
	    <target name="fileErrorAndFatal" xsi:type="FilteringWrapper" condition="level &gt;= LogLevel.Error">
	      <target xsi:type="File" fileName="${LogFilePath}-ErrorAndFatal.txt" keepFileOpen="false" encoding="utf-8" lineEnding="CRLF" layout="${FatalLayout}"/>
	    </target>
            <target name="mailFatal" xsi:type="Mail"
            	    smtpServer="cas.it-online.ru"
	            smtpPort="25"
		    smtpAuthentication="None"
                    subject="Message from NLog (${logger}) on ${machinename}"
		    from="PK-NLog@sdventures.com"
                    to="k.pashkov@sdventures.com"
		    layout="${message}${newline}"
                    html="false"
		    encoding="UTF-8"
		    body="Date: ${longdate}${newline}Computername: ${machinename}${newline}Loggername: ${logger}${newline}Errorlevel: ${level:uppercase=true}${newline}Messagetext:${message}">
	    </target>
	</targets>
	<rules> 
	      <logger name="*" minlevel="Trace" writeTo="fileAsTrace,fileAsDebug,fileAsInfo,fileAsWarn,fileAsError,fileAsFatal"/> 
	      <logger name="*" minlevel="Debug" writeTo="coloredConsole"/>
	      <logger name="*" minlevel="Error" writeTo="fileErrorAndFatal"/>
	      <logger name="*" minlevel="Fatal" writeTo="mailFatal"/>
	</rules>
</nlog>
```