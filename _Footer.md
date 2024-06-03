DEMO2024

Первым шагом нам необходимо разобраться, сконфигурировать виртуальные коммутаторы. Те самые vmbrN, к которым вы так привыкли. Взгляните на схему

![image](https://github.com/shiraorie/demo2024/assets/170707279/10e5478f-9e5a-4f3a-9774-76e2ecfd74c3)

![image](https://github.com/shiraorie/demo2024/assets/170707279/5d82e44b-5910-4740-8bbc-98295de1c469)


На этой схеме указаны виртуальные коммутаторы и их названия, что необходимо будет создать (кроме vmbr0. это выход во внешнюю сеть, он есть по-умолчанию). Также на схему нанесены ВМ и к каким виртуальным коммутаторам они подключены.

1. Сетевая связность - между HQ и BRANCH
Выполение:
HQ-R:
Задаём сразу FQDN - выбор имени домена произвольный:

![image](https://github.com/shiraorie/demo2024/assets/170707279/81ca4411-83bc-448d-aa7c-bf2721049532)

Далее настроим ip адресацию, ip адреса сделаем для всех уникальными но пока и так сойдет
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Word.Document>
<meta name=Generator content="Microsoft Word 15">
<meta name=Originator content="Microsoft Word 15">
<link rel=File-List
href="file:///C:/Users/9C63~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--[if gte mso 9]><xml>
 <o:OfficeDocumentSettings>
  <o:RelyOnVML/>
  <o:AllowPNG/>
 </o:OfficeDocumentSettings>
</xml><![endif]-->
<link rel=themeData
href="file:///C:/Users/9C63~1/AppData/Local/Temp/msohtmlclip1/01/clip_themedata.thmx">
<link rel=colorSchemeMapping
href="file:///C:/Users/9C63~1/AppData/Local/Temp/msohtmlclip1/01/clip_colorschememapping.xml">
<!--[if gte mso 9]><xml>
 <w:WordDocument>
  <w:View>Normal</w:View>
  <w:Zoom>0</w:Zoom>
  <w:TrackMoves/>
  <w:TrackFormatting/>
  <w:PunctuationKerning/>
  <w:ValidateAgainstSchemas/>
  <w:SaveIfXMLInvalid>false</w:SaveIfXMLInvalid>
  <w:IgnoreMixedContent>false</w:IgnoreMixedContent>
  <w:AlwaysShowPlaceholderText>false</w:AlwaysShowPlaceholderText>
  <w:DoNotPromoteQF/>
  <w:LidThemeOther>RU</w:LidThemeOther>
  <w:LidThemeAsian>ZH-CN</w:LidThemeAsian>
  <w:LidThemeComplexScript>X-NONE</w:LidThemeComplexScript>
  <w:Compatibility>
   <w:BreakWrappedTables/>
   <w:SnapToGridInCell/>
   <w:WrapTextWithPunct/>
   <w:UseAsianBreakRules/>
   <w:DontGrowAutofit/>
   <w:SplitPgBreakAndParaMark/>
   <w:EnableOpenTypeKerning/>
   <w:DontFlipMirrorIndents/>
   <w:OverrideTableStyleHps/>
  </w:Compatibility>
  <w:DoNotOptimizeForBrowser/>
  <m:mathPr>
   <m:mathFont m:val="Cambria Math"/>
   <m:brkBin m:val="before"/>
   <m:brkBinSub m:val="&#45;-"/>
   <m:smallFrac m:val="off"/>
   <m:dispDef/>
   <m:lMargin m:val="0"/>
   <m:rMargin m:val="0"/>
   <m:defJc m:val="centerGroup"/>
   <m:wrapIndent m:val="1440"/>
   <m:intLim m:val="subSup"/>
   <m:naryLim m:val="undOvr"/>
  </m:mathPr></w:WordDocument>
</xml><![endif]--><!--[if gte mso 9]><xml>
 <w:LatentStyles DefLockedState="false" DefUnhideWhenUsed="false"
  DefSemiHidden="false" DefQFormat="false" DefPriority="99"
  LatentStyleCount="371">
  <w:LsdException Locked="false" Priority="0" QFormat="true" Name="Normal"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 1"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 2"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 3"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 4"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 5"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 6"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 7"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 8"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 9"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 1"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 2"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 3"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 4"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 5"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 6"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 7"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 8"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="header"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footer"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index heading"/>
  <w:LsdException Locked="false" Priority="35" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="caption"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of figures"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope return"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="line number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="page number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of authorities"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="macro"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="toa heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 5"/>
  <w:LsdException Locked="false" Priority="10" QFormat="true" Name="Title"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Closing"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Signature"/>
  <w:LsdException Locked="false" Priority="1" SemiHidden="true"
   UnhideWhenUsed="true" Name="Default Paragraph Font"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Message Header"/>
  <w:LsdException Locked="false" Priority="11" QFormat="true" Name="Subtitle"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Salutation"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Date"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Note Heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Block Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   QFormat="true" Name="Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="FollowedHyperlink"/>
  <w:LsdException Locked="false" Priority="22" QFormat="true" Name="Strong"/>
  <w:LsdException Locked="false" Priority="20" QFormat="true" Name="Emphasis"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Document Map"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Plain Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="E-mail Signature"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Top of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Bottom of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   QFormat="true" Name="Normal (Web)"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   QFormat="true" Name="HTML Acronym"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Cite"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   QFormat="true" Name="HTML Code"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Definition"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Keyboard"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   QFormat="true" Name="HTML Preformatted"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Sample"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Typewriter"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Variable"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Table"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation subject"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="No List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Contemporary"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Elegant"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Professional"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Balloon Text"/>
  <w:LsdException Locked="false" Priority="39" Name="Table Grid"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Theme"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Placeholder Text"/>
  <w:LsdException Locked="false" Priority="1" QFormat="true" Name="No Spacing"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 1"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 1"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Revision"/>
  <w:LsdException Locked="false" Priority="34" QFormat="true"
   Name="List Paragraph"/>
  <w:LsdException Locked="false" Priority="29" QFormat="true" Name="Quote"/>
  <w:LsdException Locked="false" Priority="30" QFormat="true"
   Name="Intense Quote"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 1"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 1"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 2"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 2"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 2"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 3"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 3"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 3"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 4"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 4"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 4"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 5"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 5"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 5"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 6"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 6"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 6"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="19" QFormat="true"
   Name="Subtle Emphasis"/>
  <w:LsdException Locked="false" Priority="21" QFormat="true"
   Name="Intense Emphasis"/>
  <w:LsdException Locked="false" Priority="31" QFormat="true"
   Name="Subtle Reference"/>
  <w:LsdException Locked="false" Priority="32" QFormat="true"
   Name="Intense Reference"/>
  <w:LsdException Locked="false" Priority="33" QFormat="true" Name="Book Title"/>
  <w:LsdException Locked="false" Priority="37" SemiHidden="true"
   UnhideWhenUsed="true" Name="Bibliography"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="TOC Heading"/>
  <w:LsdException Locked="false" Priority="41" Name="Plain Table 1"/>
  <w:LsdException Locked="false" Priority="42" Name="Plain Table 2"/>
  <w:LsdException Locked="false" Priority="43" Name="Plain Table 3"/>
  <w:LsdException Locked="false" Priority="44" Name="Plain Table 4"/>
  <w:LsdException Locked="false" Priority="45" Name="Plain Table 5"/>
  <w:LsdException Locked="false" Priority="40" Name="Grid Table Light"/>
  <w:LsdException Locked="false" Priority="46" Name="Grid Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="Grid Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="Grid Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="46" Name="List Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="List Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="List Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 6"/>
 </w:LatentStyles>
</xml><![endif]-->
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;
	mso-font-charset:204;
	mso-generic-font-family:roman;
	mso-font-pitch:variable;
	mso-font-signature:-536869121 1107305727 33554432 0 415 0;}
@font-face
	{font-family:Calibri;
	panose-1:2 15 5 2 2 2 4 3 2 4;
	mso-font-charset:204;
	mso-generic-font-family:swiss;
	mso-font-pitch:variable;
	mso-font-signature:-469750017 -1073732485 9 0 511 0;}
@font-face
	{font-family:Roboto;
	mso-font-alt:"Times New Roman";
	mso-font-charset:0;
	mso-generic-font-family:roman;
	mso-font-pitch:auto;
	mso-font-signature:0 0 0 0 0 0;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{mso-style-update:auto;
	mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-parent:"";
	margin-top:0cm;
	margin-right:0cm;
	margin-bottom:8.0pt;
	margin-left:0cm;
	line-height:107%;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;
	mso-fareast-language:EN-US;}
.MsoChpDefault
	{mso-style-type:export-only;
	mso-default-props:yes;
	font-size:10.0pt;
	mso-ansi-font-size:10.0pt;
	mso-bidi-font-size:10.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;}
@page WordSection1
	{size:612.0pt 792.0pt;
	margin:2.0cm 42.5pt 2.0cm 3.0cm;
	mso-header-margin:36.0pt;
	mso-footer-margin:36.0pt;
	mso-paper-source:0;}
div.WordSection1
	{page:WordSection1;}
-->
</style>
<!--[if gte mso 10]>
<style>
 /* Style Definitions */
 table.MsoNormalTable
	{mso-style-name:"Обычная таблица";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-parent:"";
	mso-padding-alt:0cm 5.4pt 0cm 5.4pt;
	mso-para-margin:0cm;
	mso-para-margin-bottom:.0001pt;
	mso-pagination:widow-orphan;
	font-size:10.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;}
table.MsoTableGrid
	{mso-style-name:"Сетка таблицы";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-priority:39;
	mso-style-unhide:no;
	border:solid windowtext 1.0pt;
	mso-border-alt:solid windowtext .5pt;
	mso-padding-alt:0cm 5.4pt 0cm 5.4pt;
	mso-border-insideh:.5pt solid windowtext;
	mso-border-insidev:.5pt solid windowtext;
	mso-para-margin:0cm;
	mso-para-margin-bottom:.0001pt;
	mso-pagination:widow-orphan;
	font-size:10.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;}
</style>
<![endif]-->
</head>

<body lang=RU style='tab-interval:35.4pt'>
<!--StartFragment-->


Имя устройства | IPv4 | NIC
-- | -- | --
ISP | DHCP | INTERNET
  | 11.11.11.1/24 | ISP-HQ
  | 22.22.22.1/24 | ISP-BR
  | 33.33.33.1/24 | ISP-CLI
  |   |  
HQ-R | 11.11.11.11/24 (Static or DHCP) | ISP-HQ
  | 192.168.100.1/26 | HQ
  | 44.44.44.1/24 | CLI-HQ
  | 172.16.100.1/24 | TUNNEL
  |   |  
HQ-SRV | 192.168.100.2/26   (DHCP) | HQ
  |   |  
BR-R | 22.22.22.22/24   (Static or DHCP) | ISP-BR
  | 192.168.200.1/28 | BR
  | 172.16.100.2/24 | TUNNEL
  |   |  
BR-SRV | 192.168.200.2/28 | BR
  |   |  
HQ-CLI | 192.168.100.5/26 (DHCP) | HQ
  |   |  
HQ-AD | 192.168.100.2/26 | HQ



<!--EndFragment-->
</body>

</html>
Чтобы настроить адресацию переходим:

![image](https://github.com/shiraorie/demo2024/assets/170707279/cdacb9a5-2107-49cc-b8b0-49dd3852ca30)

Ens18 идет к ISP, ens19 к HQ-SRV, ens20 это временное подключение к CLi

![image](https://github.com/shiraorie/demo2024/assets/170707279/5d082051-1cc5-4c5d-9bc7-13880a812628)

Далее настроим NAT,

![image](https://github.com/shiraorie/demo2024/assets/170707279/4f107767-2ae4-4bdf-a8e4-d551aa213d68)

![image](https://github.com/shiraorie/demo2024/assets/170707279/91f7547e-13ca-4ba3-95a1-49506e764270)

Сразу как закончили с конфигурацией, не забудьте поставить nftables в автозагрузку, а также перезапустить его.

![image](https://github.com/shiraorie/demo2024/assets/170707279/70afa587-b225-4dc4-8bc4-2c39f578f725)

В заключении мы должны разрешить kernel нашей ВМ HQ разрешить пересылать пакеты с одного интерфейса на другой. Для этого перейдем в файл sysctl

![image](https://github.com/shiraorie/demo2024/assets/170707279/b6dea727-35e1-4df8-85aa-1fbb9cc2da94)

Здесь необходимо раскомментить строчку net.ipv4.ip_forwrd=1 и тоже самое только для ipv6

![image](https://github.com/shiraorie/demo2024/assets/170707279/c93d8683-ac89-4691-9eb9-8325990a1845)

После мы пишем sysctl –p

![image](https://github.com/shiraorie/demo2024/assets/170707279/f7b3ca9f-98f5-4329-9f14-b10aa00f5d89)

Теперь настроим gre туннель между HQ-R и BR-R. Для это перейдем обратно в network interfaces

![image](https://github.com/shiraorie/demo2024/assets/170707279/29dcbda0-6ba1-4cc4-9904-9de2c138069c)

Не забываем перезапустить интерфейс после настройки
Продолжаем настраивать данный маршрутизатор:
•	Обновим списки пакетов и установим frr для реализации динамической внутренней маршрутизации:

![image](https://github.com/shiraorie/demo2024/assets/170707279/3b2adcf3-3450-4a1c-a245-5249a3b84365)

•	В файле /etc/frr/daemons - включим поддержку OSPFv2 (IPv4) и OSPFv3 (для тех кто трогает IPv6):

![image](https://github.com/shiraorie/demo2024/assets/170707279/7eb93143-6512-44f8-9714-5ede789c8d1d)

•	После чего включаем и добавляем в автозагрузку службу frr
![image](https://github.com/shiraorie/demo2024/assets/170707279/2031b187-7c3b-4b28-ad16-28aa630d1b7f)

1.	Переходим к настройки OSPF
2.	Настраиваем OSPFv2

![image](https://github.com/shiraorie/demo2024/assets/170707279/b31df507-ec74-4142-b597-55a8096e6f61)

![image](https://github.com/shiraorie/demo2024/assets/170707279/6f32c1d9-455b-4be8-9c96-8da524955d15)

Можем выходить из frr и перезапускаем его

![image](https://github.com/shiraorie/demo2024/assets/170707279/40d21f16-23e4-49c3-895f-6db934e85247)

Практически аналогично настраивается BR-R

![image](https://github.com/shiraorie/demo2024/assets/170707279/9786ece9-cc50-4d82-abc2-8ce1847110d0)

![image](https://github.com/shiraorie/demo2024/assets/170707279/2e3bf1e5-d6ba-41bd-8460-b31458bb3356)

![image](https://github.com/shiraorie/demo2024/assets/170707279/fee2e617-4a02-4e05-95a3-fcb8322306aa)

![image](https://github.com/shiraorie/demo2024/assets/170707279/f1d9a381-059e-48b1-a8b5-c55f42d2394b)

![image](https://github.com/shiraorie/demo2024/assets/170707279/64eff0d8-2c2b-45cf-b545-6c0ff1644cf6)

![image](https://github.com/shiraorie/demo2024/assets/170707279/3e8087dc-fbef-4151-b0dd-82d407325574)

Чтобы зайти необходимо nano /etc/frr/daemons

![image](https://github.com/shiraorie/demo2024/assets/170707279/5cfaf07d-0a2c-40bb-b7fd-ada30405f993)

![image](https://github.com/shiraorie/demo2024/assets/170707279/488f2734-07f9-4306-b100-cac772218a6f)

![image](https://github.com/shiraorie/demo2024/assets/170707279/7143c274-ab34-4258-8995-948b9dc0a251)

![image](https://github.com/shiraorie/demo2024/assets/170707279/b9349651-a710-46a3-97f6-65acd535a102)

![image](https://github.com/shiraorie/demo2024/assets/170707279/b96c30b5-ba82-4eda-97f9-71fd38adceff)

![image](https://github.com/shiraorie/demo2024/assets/170707279/e43794f3-2fa3-4289-81c8-1b56718da5b7)

BR-SRV 

![image](https://github.com/shiraorie/demo2024/assets/170707279/2c79d495-7adb-4e5b-b07f-eca40fe54895)

![image](https://github.com/shiraorie/demo2024/assets/170707279/443fdb7b-7c09-4489-aa7c-7e21a38e2a19)

Подобным образом будет выглядеть наше топология Л3

![image](https://github.com/shiraorie/demo2024/assets/170707279/db10b583-4cb8-4f2c-a09b-7d0dddb4e38f)

2. До назначаем адреса - создаём пользователей

HQ-R:

Установим и настроим DHCP-сервер и зарезервируем адрес для HQ-SRV, чтобы потом на всех остальных оконечных устройствах задавая адреса сразу создавать пользователей

Скачаем isc-dhcp-server

У вас посыпется куча ошибок – это нормально. При установке isc-dhcp-server такое случается всегда. Просто никого это не заботит хххх. Давайте перейдём к настройке этого сервиса.
 
Первым делом нам необходимо указать, что наш DHCP сервер должен принимать запросы только с ens19 интерфейса.

![image](https://github.com/shiraorie/demo2024/assets/170707279/44164680-c10e-40a1-b1fb-baacab1a32c2)

На скриншоте видно какой файл и какую строчку нужно туда добавить. После этого изменения можем переходить к конфигурации DHCP-пула. 

![image](https://github.com/shiraorie/demo2024/assets/170707279/41dd3882-5df3-4056-b060-91aca90f1bd2)

![image](https://github.com/shiraorie/demo2024/assets/170707279/857e91d7-f254-4c2b-a31c-2fa28816c181)

HQ-SRV
Плавно переходим к настройке hq-srv
Меняем имя

![image](https://github.com/shiraorie/demo2024/assets/170707279/12d1dda2-2ca0-4355-a9b0-61c9472dce91)

![image](https://github.com/shiraorie/demo2024/assets/170707279/0e16045c-dc8c-4fb1-ba41-d546ef7e40e9)

![image](https://github.com/shiraorie/demo2024/assets/170707279/13db02a7-76e2-470b-be46-c2d0b0c2899c)

Далее создаём необходимых пользователей:

![image](https://github.com/shiraorie/demo2024/assets/170707279/1b019eba-2bf4-4340-b282-7395ae66a35d)

HQ-R:
Далее создаём необходимых пользователей:

![image](https://github.com/shiraorie/demo2024/assets/170707279/fb98f65a-e802-4b43-8c07-832c2c7420f9)

BR-R:
Далее создаём необходимых пользователей


![image](https://github.com/shiraorie/demo2024/assets/170707279/7c9eed06-d4a1-41cd-b573-c06c8d712c64)

BR-SRV
Далее создаём необходимых пользователей

![image](https://github.com/shiraorie/demo2024/assets/170707279/637d00d1-364e-4cd4-b332-3451db8880b2)

CLI
Либо статически, либо автоматически в зависимости от задания:
В текущих настольных дистрибутивах ОС Альт в качестве штатного средства управления сетевыми интерфейсами по умолчанию применяется NetworkManager; при этом обеспечено его взаимодействие с etcnet, а средствами alterator-net-eth при необходимости возможно выбрать, какой именно интерфейс какой подсистемой обслуживается.

Для настройки сети в MATE/Cinnamon/Xfce используется апплет NetworkManager. Он отображается в трее.
Также в alterator необходимо указать, что в качестве сетевой подсистемы будет использываться именно он:
•	Открываем "Пуск" -> открываем "Центр управления"также в поиске можно ввести cca)


![image](https://github.com/shiraorie/demo2024/assets/170707279/f53029db-6ae0-42dc-90b7-12feadf0af3f)

•	Выбираем "Центр управления системой" -> вводим пароль пользователя "root" -> нажимаем "ОК

![image](https://github.com/shiraorie/demo2024/assets/170707279/21db3064-0ab0-46dd-aedd-d78b8727eec3)

•	Выбираем интерфейс "ens33" ->нажимаем "Дополнительно" -> в качестве сетевой подсистемы выбираем "NetworkManager (native)", чтобы далее выполнять настройки через значок в трее -> нажимаем "ОК"

o	аналогичные действия выполняем и для интерфейса "ens19"
	ens18 - в сторону ISP для доступа в Интернет
	ens19 - для временного подключения с офисом HQ


![image](https://github.com/shiraorie/demo2024/assets/170707279/962de752-29e9-45aa-a1dd-ddcb0ecc3e3b)

•	далее настройки выполняются, через иконку в трее:
o	ПКМ нажимаем на иконку в трее -> выбираем "Параметры соединений"

![image](https://github.com/shiraorie/demo2024/assets/170707279/72642d95-2331-4d44-9848-d7ddd48d845f)

•	Выбираем необходимое "Проводное соединение" -> нажимаем "Изменение проводного соединения"

![image](https://github.com/shiraorie/demo2024/assets/170707279/4ab5d39c-1c5d-4c26-ac9c-00a5e55b50cd)

•	При необходимости задаём понятное "Имя соединения" -> переходим на вкладку "Параметры IPv4" -> выбираем необходимый "Метод" -> отмечаем чек-бокс "Требовать адресацию IPv4 для этого соединения" -> перехрдим на вкладку "Параметры IPv6"

Выбираем необходимый "Метод" -> отмечаем чек-бокс "Требовать адресацию IPv6 для этого соединения" -> нажимаем "Сохранить


![image](https://github.com/shiraorie/demo2024/assets/170707279/db5d1a40-15d2-4c04-8bfd-721c8a4154a4)

Также заходим в “Routes…” и прописываем следующее:

![image](https://github.com/shiraorie/demo2024/assets/170707279/22987916-bf59-4358-b92d-9a8437d8ad5c)

Ok -> Save

•	вводим пароль пользователя "root" -> нажимаем "Авторизоваться"


![image](https://github.com/shiraorie/demo2024/assets/170707279/b82b26a9-5641-42cc-ab59-60835e696193)

•	Выполняем аналогичные действия для настройки временного подключения к офису HQ:

![image](https://github.com/shiraorie/demo2024/assets/170707279/b1b8fe02-8d36-4aa0-ae67-400b823d4011)

![image](https://github.com/shiraorie/demo2024/assets/170707279/a70d5f60-dfe6-4c5f-bbad-930a72ed6c0c)

•	Для того чтобы применить изменения необходимо "Отключить" и "Включить" необходимые проводные соединения, через иконку в трее:

![image](https://github.com/shiraorie/demo2024/assets/170707279/7b2e2685-3b9c-4fe4-90f4-e06517b766e8)

Не забываем переименовать

![image](https://github.com/shiraorie/demo2024/assets/170707279/56261a65-b4ed-4bb9-9c5f-385311d3db26)

Заходим в файл nano /etc/resolv.conf

![image](https://github.com/shiraorie/demo2024/assets/170707279/98285a87-b6c3-4fc0-a943-f3847c8144cb)

Создаем нового юзера 
На клиенте создать необходимого пользователя можно через ЦУС -> выбрав вкладку "Локальные учётные записи"

•	"Пуск" -> "Центр управления" -> "Центр управления системой (ЦУС)":


![image](https://github.com/shiraorie/demo2024/assets/170707279/2749d291-b85d-4e4e-9d83-7a3023e50c0b)

•	вводим пароль пользователя "root" -> нажимаем "ОК":

![image](https://github.com/shiraorie/demo2024/assets/170707279/1eaac4ea-152c-4ae7-bfc5-5270de5e4c5d)

•	Переходим "Локальные учётные записи":

![image](https://github.com/shiraorie/demo2024/assets/170707279/28335ced-b330-4567-9b2f-ccdf65d8902a)

•	В качестве "Новая учётная запись" пишим имя пользователя -> нажимаем "Создать"

![image](https://github.com/shiraorie/demo2024/assets/170707279/231e88fc-6c78-4a10-bbaa-32c8d9c56360)

•	т.к. нельзя создать пользователя с загланой буквы как указано в таблице 2 -> в "Комментарий:" можно указать "Admin" как в таблице 2 -> также задаём пароль и подтверждаем его -> нажимаем "Применить":

![image](https://github.com/shiraorie/demo2024/assets/170707279/d77b25e2-543a-477f-b76f-9ae9d1c0a827)

3. Скрипты и измерение пропускной способности

Задача:
Модуль 1: Выполнение работ по проектированию сетевой инфраструктуры
5. Измерьте пропускную способность сети между двумя узлами HQ-R-ISP по средствам утилиты iperf 3. Предоставьте описание пропускной способности канала со скриншотами.
6. Составьте backup скрипты для сохранения конфигурации сетевых устройств, а именно HQ-R BR-R. Продемонстрируйте их работу.
Выполнение:
HQ-R:
•	Необходимо установить пакет "iperf3" для проверки пропускной способности сети между серверами:

apt install -y iperf3

•	Выполнить запуск службы iperf3:

systemctl enable --now iperf3

•	запустим iperf3 в режиме клиента, используя флаг -c, и укажем хост, на котором работает сервер -> ISP (11.11.11.1):

iperf3 -c 11.11.11.1

![image](https://github.com/shiraorie/demo2024/assets/170707279/72611071-a6ce-447a-8aad-41164359b4da)

•	при помощи параметра "--get-server-output" - можно получить более детальный результат:
•	
o	если необходимо получить результаты сервера в выводе клиента

•	при помощи параметра "--logfile /path/to/file" - можно указать путь к файлу в который записать вывод данной каманды в качестве отчёта
HQ-R:
Создаём файл по пути ~/backup-script.sh:


![image](https://github.com/shiraorie/demo2024/assets/170707279/c86c66fb-9fbc-490c-8a5f-590f3c3e4d18)

1.	Задаём права на исполнение скрипту
2.	Запускаем
3.	Проверяем


![image](https://github.com/shiraorie/demo2024/assets/170707279/d726bb8f-883f-4892-b86f-779c20a63d34)

BR-R:
Также создаём файл по пути на BR-R ~/backup-script.sh:


![image](https://github.com/shiraorie/demo2024/assets/170707279/734b13d9-738f-4d0f-999b-383fc91d8dbf)

![image](https://github.com/shiraorie/demo2024/assets/170707279/4e809a3d-879d-4464-99a8-30d7aebed7a2)

4. Настройка SSH и системы управления трафиком
Выполнено:
Модуль 1: Выполнение работ по проектированию сетевой инфраструктуры
•	задания  7 и 8
Модуль 3: Эксплуатация объектов сетевой инфраструктуры
•	задание 5
Модуль 1: Выполнение работ по проектированию сетевой инфраструктуры
7. Настройте подключение по SSH для удалённого конфигурирования устройства HQ-SRV по порту 2222. Учтите, что вам необходимо перенаправить трафик на этот порт по средствам контролирования трафика
8. Настройте контроль доступа до HQ-SRV по SSH со всех устройств, кроме CLI.
P.S. а также прокинуть порт для "MediaWiki должна быть доступна извне через порт 8080"
Модуль 3: Эксплуатация объектов сетевой инфраструктуры
5. Настройте систему управления трафиком на роутере BR-R для контроля входящего трафика в соответствии со следующими правилами:
•	a. Разрешите подключения к портам DNS (порт 53), HTTP (порт 80) и HTTPS (порт 443) для всех клиентов. Эти порты необходимы для работы настраиваемых служб.
•	b. Разрешите работу выбранного протокола организации защищенной связи. Разрешение портов должно быть выполнено по принципу "необходимо и достаточно". 
•	c. Разрешите работу протоколов ICMP (протокол управления сообщениями Internet).
•	d. Разрешите работу протокола SSH (Secure Shell) (SSH используется для безопасного удаленного доступа и управления устройствами). 
•	e. Запретите все прочие подключения. 
•	f. Все другие подключения должны быть запрещены для обеспечения безопасности сети.
Выполнение:
HQ-SRV:
Поставим ссш

![image](https://github.com/shiraorie/demo2024/assets/170707279/8afed8aa-e5d3-4b46-99b7-e31aa266c3d0)

Редактируем файл /etc/ssh/sshd_config:
1.	Меняем стандартный порт на порт в соответствие с заданием;
2.	Перезапускаем службу sshd


![image](https://github.com/shiraorie/demo2024/assets/170707279/4b6965ed-6236-4d5a-b7b1-337f871c8ab2)

![image](https://github.com/shiraorie/demo2024/assets/170707279/02822f89-4872-4044-962a-b49f2a2d5d5d)

![image](https://github.com/shiraorie/demo2024/assets/170707279/e85a40ed-5650-4c92-842e-8d6def090b9f)

HQ-R:
•	Включаем и добавляем в автозагрузку службу nftables(на всех машинах где она используется):

systemctl enable --now nftables

•	добавим цепочку "prerouting" в таблицу "nat"
•	
o	PREROUTING — предназначена для первичной обработки входящих пакетов, адресованных как непосредственно серверу, так и другим узлам сети. Сюда попадает абсолютно весь входящий трафик для дальнейшего анализа


![image](https://github.com/shiraorie/demo2024/assets/170707279/0e10d370-edeb-4c4b-8473-fd00cc0652ba)

•	перезапускаем службу nftables:

systemctl restart nftables

Проверяем:
BR-R:
•	подключаемся по ssh под пользователем admin на внешний IPv4 и IPv6 адрес HQ-R, а попадаем на HQ-SRV:


![image](https://github.com/shiraorie/demo2024/assets/170707279/ac11f7fb-305c-4182-b536-e937b20013a4)

Нам необходимо настроить DNS сервер. Будем использовать dnsmasq. Он проще в настройке, да и в целом есть в разы меньше ресурсов, нежели BIND. Для наших зон этого будет достаточно.
 
Настраивать будем на HQ-SRV. Установим для начала dnsmasq


![image](https://github.com/shiraorie/demo2024/assets/170707279/98e5b716-99ae-4f41-9bec-933327d31b63)

Если интернета нет, то прописываем в /etc/resolv.conf следующее

![image](https://github.com/shiraorie/demo2024/assets/170707279/e5bd91a2-86da-4683-8e57-46b9e9c0c003)

![image](https://github.com/shiraorie/demo2024/assets/170707279/803e709e-45bc-477e-bf9e-9e17250c1f33)

Открываем конфигурационный файл dnsmasq

![image](https://github.com/shiraorie/demo2024/assets/170707279/7392d2c5-5d64-4af4-9257-b72f05516781)

В самом конце (чтобы быстрее до него добраться нажимаем ctrl+end) добавляем следующее

![image](https://github.com/shiraorie/demo2024/assets/170707279/3df8163a-bacb-4fd6-bd0b-bac9fbb7e5a5)

Теперь открываем скрипт-инициализации сервиса dnsmasq

![image](https://github.com/shiraorie/demo2024/assets/170707279/722326d7-65d7-4cfc-9bbe-8f08a415b412)

 ищем строчку DNSMASQ_OPTS

![image](https://github.com/shiraorie/demo2024/assets/170707279/abd0920d-9247-459f-859f-898e64c8679f)

Убираем оттуда –local-service

![image](https://github.com/shiraorie/demo2024/assets/170707279/46ba85de-9003-4d32-a9c7-0f31ec439d18)

Сохраняем, выходим из конфигурационного файла и перезагружаем сервис dnsmasq

![image](https://github.com/shiraorie/demo2024/assets/170707279/789141d0-1c74-499c-84c7-253a8fe95b4d)

Проверяем работу

![image](https://github.com/shiraorie/demo2024/assets/170707279/6eaea20f-5739-4502-bfc4-18408cf33b07)

Все работает, прекрасно. Теперь мы наконец-то можем везде поправить resolv.conf

![image](https://github.com/shiraorie/demo2024/assets/170707279/e196937b-5ba8-42a2-91b7-4b04a4fea3a7)

12. Настройте синхронизацию времени между сетевыми устройствами по протоколу NTP
Выполнение:
HQ-R:
Настройка NTP сервера:

•	Установим пакет [chrony](https://chrony-project.org/):

apt install -y chrony
•	Приводим конфигурационный файл "[chrony.conf](https://manpages.ubuntu.com/manpages/impish/man5/chrony.conf.5.html)" к следующему виду:

nano /etc/chrony/chrony.conf

![image](https://github.com/shiraorie/demo2024/assets/170707279/e49867da-8da0-4666-a0c1-ab295dd98b15)

где:
server 127.0.0.1 iburst prefer - указываем сервером синхронизации самого себя, опция «iburst» принудительно отправляет сразу несколько пакетов для точности синхронизации, опция «prefer» говорит о том, что это будет предпочитаемый сервер;
hwtimestamp * - опция, чтобы сетевой интерфейс считал собственный источник времени верным и синхронизировал клиентов с ним;
local stratum 5 - устанавливаем для себя значение по stratum = 5;
allow -    кому разрешается подключаться к серверу и запрашивать время: чтобы не перечеслять все используемые в задании IPv4 и IPv6 сети, используется 0/0 и ::/0; (закомментированный блок писать не надо, как пример описание всех используемых в задании сетей)
•	Запускаем и добавляем в автозагрузку службу chronyd: И не забываем рестартать сервис

systemctl enable --now chrony

systemctl restart chrony

![image](https://github.com/shiraorie/demo2024/assets/170707279/e3421ddc-0737-488e-8cfc-6cded320d835)

Проверяем:

![image](https://github.com/shiraorie/demo2024/assets/170707279/6c11acc8-c675-408d-8a1a-2ccfc3c1ef0c)

•	Настроим московский часовой пояс (UTC +3):

timedatectl set-timezone Europe/Moscow
Проверяем:

![image](https://github.com/shiraorie/demo2024/assets/170707279/13c9ca28-5fdc-4469-add7-d4f7e3e5638c)

Настройка NTP клиентов:
HQ-SRV:

•	Настроим московский часовой пояс (UTC +3):

timedatectl set-timezone Europe/Moscow

•	Установим пакет [chrony](https://chrony-project.org/):

apt install -y chrony

•	Приводим конфигурационный файл "[chrony.conf](https://manpages.ubuntu.com/manpages/impish/man5/chrony.conf.5.html)" к следующему виду:

nano /etc/chrony/chrony.conf

![image](https://github.com/shiraorie/demo2024/assets/170707279/da256d30-fe0c-41ed-abfd-5adfafd9810e)

где:

192.168.100.1 - IPv4 адрес HQ-R;

•	Запускаем и добавляем в автозагрузку службу chronyd:

systemctl enable --now chronyd

systemctl restart chrony

Проверяем:
•	с клиента HQ-SRV:

![image](https://github.com/shiraorie/demo2024/assets/170707279/7374caaf-032c-4bc5-a554-befae8572c33)

•	с сервера HQ-R:

![image](https://github.com/shiraorie/demo2024/assets/170707279/48dc1db8-8772-4644-af7c-969dadfcc896)

BR-R | BR-SRV | CLI:
Настройка аналогична HQ-SRV - за исключением указания соответствующих адресов IPv4 и IPv6 HQ-R
13. Настройте сервер домена
Задание:
3. Настройте сервер домена выбор, его типа обоснуйте, на базе HQ-SRV через web интерфейс, выбор технологий обоснуйте
•	a. Введите машины BR-SRV и CLI в данный домен
•	b. Организуйте отслеживание подключения к домену
Выполнение:
HQ-SRV:
Выбор домена - AD + Samba DC 

apt install -y samba krb5-config winbind smbclient

Появится синие окно не пугайтесь так и надо. В первой окне вписываем имя домена demo.prof, а во втором имя нашего сервера hq-srv
1.	Проверяем что установлено имя в формате FQDN;
2.	Задаём domainname;
3.	Очищаем конфигурацию samba;
4.	Разворачиваем контроллер домена Active Directory на базе SambaDC с BIND9_DLZ в качестве DNS

![image](https://github.com/shiraorie/demo2024/assets/170707279/7bf2f40b-8e92-4b91-8d7f-72c6d51ad941)

![image](https://github.com/shiraorie/demo2024/assets/170707279/2060a980-60e9-46ef-b4a4-58277873ee5c)

![image](https://github.com/shiraorie/demo2024/assets/170707279/047ec7ca-3ce1-4d23-b6b2-9df5313546ec)

Samba-tool domain provision --realm=demo.prof --domain=demo –adminpass=”PAssw0rd” --dnsbackend=SAMBA_INTERNAL  --option=”dns forwrder=192.168.100.2:5353” --server-role=dc --use-rfc2307

ВЫ МОЖЕТЕ НАПИСАТЬ ТОЛЬКО Samba-tool domain provision , А ОСТАЛЬНОЕ ОНО СПРОСИТ САМО

![image](https://github.com/shiraorie/demo2024/assets/170707279/254fbd58-bcdb-48f7-bf40-849b7103117b)

1.	Включаем samba;
2.	Копируем шаблон для rkb5.conf

![image](https://github.com/shiraorie/demo2024/assets/170707279/635cea6b-2fd8-42aa-aade-215d2a36f1dc)

Таким образом, получаем работоспособный DNS и контроллер домена:
Или не получаем так как в данном случае вы получите конфликт двух ДНС, поэтому мы изменим порт dnsmasq

![image](https://github.com/shiraorie/demo2024/assets/170707279/a1f09745-f7c0-4a6f-97b5-fb05ca41f176)

Необходимо раскомментить строчку 

![image](https://github.com/shiraorie/demo2024/assets/170707279/73aab20a-f7de-456b-b656-ec1bf05b442d)

Перезагружаем dnsmasq и samba

![image](https://github.com/shiraorie/demo2024/assets/170707279/5aeac663-4b50-41ed-a8ed-a840b8ee0b5c)

ПЕРЕЗАПУСКАЕМ ТАЧКУ
Проверяем что все работает

![image](https://github.com/shiraorie/demo2024/assets/170707279/55ee6c4f-4950-4185-a1fb-4033ac7a1101)

CLI:
Ставим необходимые пакеты:

Установим пакет task-auth-ad-sssd:

apt-get update && apt-get install -y task-auth-ad-sssd

У вас вылезет ошибка о конфликте с пакетом alterator-dateline, его необходимо удалить

apt-get remove alterato-dateline

После пропишем инсталл еще раз

apt-get install -y task-auth-ad-sssd

•	Переходим к редактированию временного соединения и в качестве DNS-сервера прописываем адрес HQ-SRV, а также указываем поисковый домен:

![image](https://github.com/shiraorie/demo2024/assets/170707279/b6dbba96-68f9-45d2-bf98-1850220fbe5d)

Переходим в Центр управления системой на вкладке Пользователи выбираем Аутентификация

![image](https://github.com/shiraorie/demo2024/assets/170707279/62e8ab03-1ab7-4cee-9611-7e6867151088)

•	Выбираем Домен Active Directory нажимаем Применить:

![image](https://github.com/shiraorie/demo2024/assets/170707279/fca8a62c-abe0-488b-98cb-4bbf36f48fa1)

•	Вводим пароль администратора домена:

![image](https://github.com/shiraorie/demo2024/assets/170707279/c756d7c3-8434-42a0-8138-0037c9080dc0)

•	нажимаем ОК и перезагружаем систему:

![image](https://github.com/shiraorie/demo2024/assets/170707279/4357b0ee-5e64-4b30-b80d-bd23aad3841b)

•	В качестве проверки после перезагрузки, можно аутентифицироваться из-под доменного пользователя administrator:

![image](https://github.com/shiraorie/demo2024/assets/170707279/1b08eef7-c161-4426-ac1f-a013417c239b)

Организуем отслеживание подключения к домену:
CLI:
На клиенте с граф. интерфейсом установим Модуль удаленного управления базой данных конфигурации (ADMC)
•	Установим пакет admc:

apt-get install -y admc

•	Для использования ADMC необходимо предварительно получить ключ Kerberos для администратора домена. Получить ключ Kerberos можно, например, выполнив следующую команду:

o	из под обычного пользователя

kinit administrator

•	Запуск ADMC осуществляется из меню запуска приложений: пункт Системные → ADMC или из командной строки (команда admc).

o	На вкладке Computers в граф. режиме удобно отслеживать подключение к домену;

![image](https://github.com/shiraorie/demo2024/assets/170707279/85ea9f08-c778-45c6-aad4-6d0ad86c2fef)

•	Также сдесь же, на вкладке Users - создаём доменных пользователей согласно Таблице №2:
o	созданные ранее локальные пользователя согласно данной таблице - не вызовут конфликта, так как они не соответствуют в точности с требуемыми в Таблице №2 (регистр, пробелы)
o	так же данные пользователя потребуются для файлового сервера

![image](https://github.com/shiraorie/demo2024/assets/170707279/f67012be-443f-42d3-bba4-e16d8c3fb409)

•	Нажимаем ПКМ по Users выбираем Создать затем Пользователь и заполняем форму - нажимаем ОК:


![image](https://github.com/shiraorie/demo2024/assets/170707279/5ee2cda9-877c-42ae-93f4-704ea7045586)

![image](https://github.com/shiraorie/demo2024/assets/170707279/c66e3427-ef6e-4e31-87e3-873598ed5a7b)

![image](https://github.com/shiraorie/demo2024/assets/170707279/cd80da2b-80cc-46c6-8ddf-939fe25d5531)

![image](https://github.com/shiraorie/demo2024/assets/170707279/da7b217a-21f9-4801-a907-5317a1a3f94c)

•	Также создадим группы: Admins, Branch admins и Network admins и поместим соответствующих пользователей в соответствующие группы:
o	пригодится для настройки файлового сервера:
Два раз кликаем на созданную группу и добавлеям к ней соответствующего погльзователя

![image](https://github.com/shiraorie/demo2024/assets/170707279/d79abe02-26f8-40ce-b55e-0acb8274a1dd)

BR-SRV:
Проверяем что мы знаем о домене

![image](https://github.com/shiraorie/demo2024/assets/170707279/3d76daf0-d9c1-48d1-9a47-66ea1ce5735b)

Ставим необходимые пакеты:
Установка\настройка Samba и ввод в домен
Устанавливаем необходимые пакеты:

apt install samba cifs-utils winbind libnss-winbind libpam-winbind krb5-user –y

Конфигурационный файл Samba /etc/samba/smb.conf приводим к виду: 

![image](https://github.com/shiraorie/demo2024/assets/170707279/2cb3810d-2c93-4fbc-956a-272adae8d4f0)

В файл /etc/hosts прописываем инфу по нашему серверу

![image](https://github.com/shiraorie/demo2024/assets/170707279/a971caf4-8cb0-48a5-8f4a-2b4c234179ab)

В файл krb5 добавим имя нашего домена

![image](https://github.com/shiraorie/demo2024/assets/170707279/2ef9a243-6299-41e0-ae9d-92c97048092d)

![image](https://github.com/shiraorie/demo2024/assets/170707279/a41cb1f5-9a12-4613-a4a9-8750fb36243c)

Файле nsswich разрешим айтентификацию

![image](https://github.com/shiraorie/demo2024/assets/170707279/de0c3918-e147-4a03-a092-e2f89fa55b12)

![image](https://github.com/shiraorie/demo2024/assets/170707279/aafcd8f0-4d87-4954-af3f-ef741f38aee6)

Получим сертификат от сервера 

![image](https://github.com/shiraorie/demo2024/assets/170707279/84990021-5121-48e5-8af7-02898b18ce1f)

Теперь можем вводить тачку в домен

net ads join -U [Administrator@DEMO.PROF](mailto:Administrator@DEMO.PROF)

Вывод об успешном присоединении к домену:

Enter Administrator@DEMO.PROF's password:

Using short domain name -- SYSOS

Joined 'DATASTORE1' to dns domain 'DEMO.PROF'

Навсякий пожарный рестартнем винбинв

systemctl restart winbind

Проверяем что мы вошли для этого посмотрим что мы видим юзеров

![image](https://github.com/shiraorie/demo2024/assets/170707279/5c341f28-41c4-4b5c-bc80-70b690ad8fcf)

Доставим утилиты для авторизации пользователей в домене

![image](https://github.com/shiraorie/demo2024/assets/170707279/0b98c18c-cde9-4e07-9e37-b8e357723d3c)

![image](https://github.com/shiraorie/demo2024/assets/170707279/bf615e35-061e-4bd0-a9f1-cb3638103d72)

поправьте конфигурацию: /etc/pam.d/common-auth расположив модули так? Если она выглядит так как на рисунке то нечего править не нужно

![image](https://github.com/shiraorie/demo2024/assets/170707279/1b54aaec-4d89-4807-a1ed-cb22994c0535)

Теперь создадим скрипт, чтобы при авторизации автоматически создавался каталог для юзера

![image](https://github.com/shiraorie/demo2024/assets/170707279/10f760d5-a38e-4e0f-b0ec-42b1d9c9e50a)

Не пугайтесь что там нехера нет \то нормально впишем все с нуля

![image](https://github.com/shiraorie/demo2024/assets/170707279/9ca637d6-1b35-4ad9-aa7d-5b009c961803)

И проверим что самба нас видит для этого на hq-srv вводим smbstatus

![image](https://github.com/shiraorie/demo2024/assets/170707279/89d133c6-c567-4859-b9b6-1a62ef39dfa0)

Ура как мы видим обе тачки в дормене
Реализуйте файловый SMB или NFS сервер
Задание:
4. Реализуйте файловый SMB или NFS (выбор обоснуйте) сервер на базе сервера HQ-SRV.
•	a. Должны быть опубликованы общие папки по названиям:
o	i. Branch_Files - только для пользователя Branch admin;
o	ii. Network - только для пользователя Network admin;
o	iii. Admin_Files - только для пользователя Admin;
•	b. Каждая папка должна монтироваться на всех серверах в папку /mnt/ (например, /mnt/All_files) автоматически при входе доменного пользователя в систему и отключаться при его выходе из сессии. Монтироваться должны только доступные пользователю каталоги
Выполнение:
HQ-SRV:
Samba можно настроить как файловый сервер. Samba также можно настроить как сервер печати для совместного доступа к принтеру.

•	Создаём директории для общих папок:

mkdir /opt/{branch,network,admin}

•	Задаём права на созданные директории:

chmod 777 /opt/{branch,network,admin}

•	Описываем общие папки для публикации по названиям в конфигурационном файле /etc/samba/smb.conf:

nano /etc/samba/smb.conf

![image](https://github.com/shiraorie/demo2024/assets/170707279/74f5692d-ee51-4596-bbb8-13668bd26de3)

где:
[Branch_Files] - имя общей папки, для публикации требуемое по заданию;
path — указывает каталог, к которому должен быть предоставлен доступ;
writable — инвертированный синоним для read only (по умолчанию: writeable = no);
read only — если для этого параметра задано значение «yes», то пользователи службы не могут создавать или изменять файлы в каталоге (по умолчанию: read only = yes);
valid users - это список пользователей, которым должно быть разрешено входить в эту службу, в данном случае с использованием доменных пользователей указываем группу к которой они принадлежат (группы создавались ранее, через ADMC)
•	Перезапускаем службу samba:
systemctl restart samba
Проверяем:
•	Просмотр предоставляемых служб:

![image](https://github.com/shiraorie/demo2024/assets/170707279/7384d5d0-6a61-4222-b29f-8715e05ea4bd)

Настраиваем автоматическое монтирование соответствующих каталогов для доменных пользователей:
BR-SRV:
•	Устанавливаем libpam_mount:

apt install -y libpam_mount

•	Так как общие ресурсы реализованы, через smb (CIFS) - установим пакет cifs-utils:

apt install -y cifs-utils

•	Устанавливаем правило монтирования ресурса в файле /etc/security/pam_mount.conf.xml:

nano /etc/security/pam_mount.conf.xml

![image](https://github.com/shiraorie/demo2024/assets/170707279/9a9155a8-a6a3-4503-be7e-039db643bd85)

где:
uid="NAME_or_UID" — имя пользователя или диапазон присваиваемых для доменных пользователей UID (подходит и для Winbind и для SSSD);
server="hq-srv.demo.first" — имя сервера с ресурсом;
path="" — имя файлового ресурса;
mountpoint="/mnt/All_files" — путь монтирования.
Проверяем:
•	Заходим из под пользователя Admin

•	Прописываем kinit вводи пароль, перезаходим:

•	kinit [admin@DEMO.PROF](mailto:admin@DEMO.PROF)

•	Login

![image](https://github.com/shiraorie/demo2024/assets/170707279/5e8520ab-fcd1-4501-9242-9b9b46c32208)

•	  
kinit [Branch-admin@DEMO.PROF](mailto:Branch-admin@DEMO.PROF)

Login 
•	Заходим из под пользователя Branch admin:

![image](https://github.com/shiraorie/demo2024/assets/170707279/841ef437-817b-47a5-834d-594acf6e5793)

•	kinit [Network-admin@DEMO.PROF](mailto:Network-admin@DEMO.PROF)

•	Login 

•	Заходим из под пользователя Network admin:

![image](https://github.com/shiraorie/demo2024/assets/170707279/fe2b4193-6eb2-4bf4-8fbf-348b94181693)

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Word.Document>
<meta name=Generator content="Microsoft Word 15">
<meta name=Originator content="Microsoft Word 15">
<link rel=File-List
href="file:///C:/Users/9C63~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--[if gte mso 9]><xml>
 <o:OfficeDocumentSettings>
  <o:RelyOnVML/>
  <o:AllowPNG/>
 </o:OfficeDocumentSettings>
</xml><![endif]-->
<link rel=themeData
href="file:///C:/Users/9C63~1/AppData/Local/Temp/msohtmlclip1/01/clip_themedata.thmx">
<link rel=colorSchemeMapping
href="file:///C:/Users/9C63~1/AppData/Local/Temp/msohtmlclip1/01/clip_colorschememapping.xml">
<!--[if gte mso 9]><xml>
 <w:WordDocument>
  <w:View>Normal</w:View>
  <w:Zoom>0</w:Zoom>
  <w:TrackMoves/>
  <w:TrackFormatting/>
  <w:PunctuationKerning/>
  <w:ValidateAgainstSchemas/>
  <w:SaveIfXMLInvalid>false</w:SaveIfXMLInvalid>
  <w:IgnoreMixedContent>false</w:IgnoreMixedContent>
  <w:AlwaysShowPlaceholderText>false</w:AlwaysShowPlaceholderText>
  <w:DoNotPromoteQF/>
  <w:LidThemeOther>RU</w:LidThemeOther>
  <w:LidThemeAsian>ZH-CN</w:LidThemeAsian>
  <w:LidThemeComplexScript>X-NONE</w:LidThemeComplexScript>
  <w:Compatibility>
   <w:BreakWrappedTables/>
   <w:SnapToGridInCell/>
   <w:WrapTextWithPunct/>
   <w:UseAsianBreakRules/>
   <w:DontGrowAutofit/>
   <w:SplitPgBreakAndParaMark/>
   <w:EnableOpenTypeKerning/>
   <w:DontFlipMirrorIndents/>
   <w:OverrideTableStyleHps/>
  </w:Compatibility>
  <w:DoNotOptimizeForBrowser/>
  <m:mathPr>
   <m:mathFont m:val="Cambria Math"/>
   <m:brkBin m:val="before"/>
   <m:brkBinSub m:val="&#45;-"/>
   <m:smallFrac m:val="off"/>
   <m:dispDef/>
   <m:lMargin m:val="0"/>
   <m:rMargin m:val="0"/>
   <m:defJc m:val="centerGroup"/>
   <m:wrapIndent m:val="1440"/>
   <m:intLim m:val="subSup"/>
   <m:naryLim m:val="undOvr"/>
  </m:mathPr></w:WordDocument>
</xml><![endif]--><!--[if gte mso 9]><xml>
 <w:LatentStyles DefLockedState="false" DefUnhideWhenUsed="false"
  DefSemiHidden="false" DefQFormat="false" DefPriority="99"
  LatentStyleCount="371">
  <w:LsdException Locked="false" Priority="0" QFormat="true" Name="Normal"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 1"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 2"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 3"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 4"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 5"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 6"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 7"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 8"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 9"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 1"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 2"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 3"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 4"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 5"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 6"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 7"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 8"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="header"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footer"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index heading"/>
  <w:LsdException Locked="false" Priority="35" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="caption"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of figures"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope return"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="line number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="page number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of authorities"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="macro"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="toa heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 5"/>
  <w:LsdException Locked="false" Priority="10" QFormat="true" Name="Title"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Closing"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Signature"/>
  <w:LsdException Locked="false" Priority="1" SemiHidden="true"
   UnhideWhenUsed="true" Name="Default Paragraph Font"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Message Header"/>
  <w:LsdException Locked="false" Priority="11" QFormat="true" Name="Subtitle"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Salutation"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Date"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Note Heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Block Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   QFormat="true" Name="Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="FollowedHyperlink"/>
  <w:LsdException Locked="false" Priority="22" QFormat="true" Name="Strong"/>
  <w:LsdException Locked="false" Priority="20" QFormat="true" Name="Emphasis"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Document Map"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Plain Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="E-mail Signature"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Top of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Bottom of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   QFormat="true" Name="Normal (Web)"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   QFormat="true" Name="HTML Acronym"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Cite"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   QFormat="true" Name="HTML Code"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Definition"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Keyboard"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   QFormat="true" Name="HTML Preformatted"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Sample"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Typewriter"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Variable"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Table"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation subject"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="No List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Contemporary"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Elegant"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Professional"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Balloon Text"/>
  <w:LsdException Locked="false" Priority="39" Name="Table Grid"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Theme"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Placeholder Text"/>
  <w:LsdException Locked="false" Priority="1" QFormat="true" Name="No Spacing"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 1"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 1"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Revision"/>
  <w:LsdException Locked="false" Priority="34" QFormat="true"
   Name="List Paragraph"/>
  <w:LsdException Locked="false" Priority="29" QFormat="true" Name="Quote"/>
  <w:LsdException Locked="false" Priority="30" QFormat="true"
   Name="Intense Quote"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 1"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 1"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 2"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 2"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 2"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 3"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 3"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 3"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 4"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 4"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 4"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 5"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 5"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 5"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 6"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 6"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 6"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="19" QFormat="true"
   Name="Subtle Emphasis"/>
  <w:LsdException Locked="false" Priority="21" QFormat="true"
   Name="Intense Emphasis"/>
  <w:LsdException Locked="false" Priority="31" QFormat="true"
   Name="Subtle Reference"/>
  <w:LsdException Locked="false" Priority="32" QFormat="true"
   Name="Intense Reference"/>
  <w:LsdException Locked="false" Priority="33" QFormat="true" Name="Book Title"/>
  <w:LsdException Locked="false" Priority="37" SemiHidden="true"
   UnhideWhenUsed="true" Name="Bibliography"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="TOC Heading"/>
  <w:LsdException Locked="false" Priority="41" Name="Plain Table 1"/>
  <w:LsdException Locked="false" Priority="42" Name="Plain Table 2"/>
  <w:LsdException Locked="false" Priority="43" Name="Plain Table 3"/>
  <w:LsdException Locked="false" Priority="44" Name="Plain Table 4"/>
  <w:LsdException Locked="false" Priority="45" Name="Plain Table 5"/>
  <w:LsdException Locked="false" Priority="40" Name="Grid Table Light"/>
  <w:LsdException Locked="false" Priority="46" Name="Grid Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="Grid Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="Grid Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="46" Name="List Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="List Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="List Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 6"/>
 </w:LatentStyles>
</xml><![endif]-->
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:Wingdings;
	panose-1:5 0 0 0 0 0 0 0 0 0;
	mso-font-charset:2;
	mso-generic-font-family:auto;
	mso-font-pitch:variable;
	mso-font-signature:0 268435456 0 0 -2147483648 0;}
@font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;
	mso-font-charset:204;
	mso-generic-font-family:roman;
	mso-font-pitch:variable;
	mso-font-signature:-536869121 1107305727 33554432 0 415 0;}
@font-face
	{font-family:Calibri;
	panose-1:2 15 5 2 2 2 4 3 2 4;
	mso-font-charset:204;
	mso-generic-font-family:swiss;
	mso-font-pitch:variable;
	mso-font-signature:-469750017 -1073732485 9 0 511 0;}
@font-face
	{font-family:Roboto;
	mso-font-alt:"Times New Roman";
	mso-font-charset:0;
	mso-generic-font-family:roman;
	mso-font-pitch:auto;
	mso-font-signature:0 0 0 0 0 0;}
@font-face
	{font-family:Consolas;
	panose-1:2 11 6 9 2 2 4 3 2 4;
	mso-font-charset:204;
	mso-generic-font-family:modern;
	mso-font-pitch:fixed;
	mso-font-signature:-536869121 64767 1 0 415 0;}
@font-face
	{font-family:"等线 Light";
	mso-font-alt:"Segoe Print";
	mso-font-charset:0;
	mso-generic-font-family:auto;
	mso-font-pitch:auto;
	mso-font-signature:0 0 0 0 0 0;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{mso-style-update:auto;
	mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-parent:"";
	margin-top:0cm;
	margin-right:0cm;
	margin-bottom:8.0pt;
	margin-left:0cm;
	line-height:107%;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;
	mso-fareast-language:EN-US;}
h3
	{mso-style-update:auto;
	mso-style-priority:9;
	mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-link:"Заголовок 3 Знак";
	mso-margin-top-alt:auto;
	margin-right:0cm;
	mso-margin-bottom-alt:auto;
	margin-left:0cm;
	mso-pagination:widow-orphan;
	mso-outline-level:3;
	font-size:13.5pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:"Times New Roman";
	font-weight:bold;}
p
	{mso-style-update:auto;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-qformat:yes;
	mso-margin-top-alt:auto;
	margin-right:0cm;
	mso-margin-bottom-alt:auto;
	margin-left:0cm;
	mso-pagination:widow-orphan;
	font-size:12.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:"Times New Roman";}
code
	{mso-style-update:auto;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-qformat:yes;
	font-family:"Courier New";
	mso-ascii-font-family:"Courier New";
	mso-fareast-font-family:"Times New Roman";
	mso-hansi-font-family:"Courier New";
	mso-bidi-font-family:"Courier New";}
pre
	{mso-style-update:auto;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-qformat:yes;
	mso-style-link:"Стандартный HTML Знак";
	margin:0cm;
	margin-bottom:.0001pt;
	mso-pagination:widow-orphan;
	tab-stops:45.8pt 91.6pt 137.4pt 183.2pt 229.0pt 274.8pt 320.6pt 366.4pt 412.2pt 458.0pt 503.8pt 549.6pt 595.4pt 641.2pt 687.0pt 732.8pt;
	font-size:10.0pt;
	font-family:"Courier New";
	mso-fareast-font-family:"Times New Roman";}
span.3
	{mso-style-name:"Заголовок 3 Знак";
	mso-style-priority:9;
	mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-locked:yes;
	mso-style-link:"Заголовок 3";
	mso-ansi-font-size:13.5pt;
	mso-bidi-font-size:13.5pt;
	font-family:"Times New Roman",serif;
	mso-ascii-font-family:"Times New Roman";
	mso-fareast-font-family:"Times New Roman";
	mso-hansi-font-family:"Times New Roman";
	mso-bidi-font-family:"Times New Roman";
	font-weight:bold;}
span.HTML
	{mso-style-name:"Стандартный HTML Знак";
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-locked:yes;
	mso-style-link:"Стандартный HTML";
	font-family:"Courier New";
	mso-ascii-font-family:"Courier New";
	mso-fareast-font-family:"Times New Roman";
	mso-hansi-font-family:"Courier New";
	mso-bidi-font-family:"Courier New";}
span.productname
	{mso-style-name:productname;
	mso-style-update:auto;
	mso-style-unhide:no;
	mso-style-qformat:yes;}
.MsoChpDefault
	{mso-style-type:export-only;
	mso-default-props:yes;
	font-size:10.0pt;
	mso-ansi-font-size:10.0pt;
	mso-bidi-font-size:10.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-fareast-font-family:Calibri;
	mso-fareast-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;}
@page WordSection1
	{size:612.0pt 792.0pt;
	margin:2.0cm 42.5pt 2.0cm 3.0cm;
	mso-header-margin:36.0pt;
	mso-footer-margin:36.0pt;
	mso-paper-source:0;}
div.WordSection1
	{page:WordSection1;}
 /* List Definitions */
 @list l0
	{mso-list-id:139616758;
	mso-list-template-ids:139616758;}
@list l0:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:36.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Symbol;}
@list l0:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:72.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l0:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:108.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l0:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:144.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l0:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:180.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l0:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:216.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l0:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:252.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l0:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:288.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l0:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:324.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l1
	{mso-list-id:608507884;
	mso-list-template-ids:608507884;}
@list l1:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:36.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Symbol;}
@list l1:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:72.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l1:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:108.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l1:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:144.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l1:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:180.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l1:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:216.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l1:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:252.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l1:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:288.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l1:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:324.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l2
	{mso-list-id:612133663;
	mso-list-template-ids:612133663;}
@list l2:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:36.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Symbol;}
@list l2:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:72.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l2:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:108.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l2:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:144.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l2:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:180.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l2:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:216.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l2:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:252.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l2:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:288.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l2:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:324.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l3
	{mso-list-id:941492290;
	mso-list-template-ids:941492290;}
@list l3:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:36.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Symbol;}
@list l3:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:72.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l3:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:108.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l3:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:144.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l3:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:180.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l3:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:216.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l3:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:252.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l3:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:288.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l3:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:324.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l4
	{mso-list-id:1019897022;
	mso-list-template-ids:1019897022;}
@list l4:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:36.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Symbol;}
@list l4:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:72.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l4:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:108.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l4:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:144.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l4:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:180.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l4:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:216.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l4:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:252.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l4:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:288.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l4:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:324.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l5
	{mso-list-id:1407342316;
	mso-list-template-ids:1407342316;}
@list l5:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:36.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Symbol;}
@list l5:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:72.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l5:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:108.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l5:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:144.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l5:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:180.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l5:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:216.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l5:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:252.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l5:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:288.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l5:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:324.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l6
	{mso-list-id:1548909252;
	mso-list-template-ids:1548909252;}
@list l6:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:36.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Symbol;}
@list l6:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:72.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l6:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:108.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l6:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:144.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l6:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:180.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l6:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:216.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l6:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:252.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l6:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:288.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l6:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:324.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l7
	{mso-list-id:1713454540;
	mso-list-template-ids:1713454540;}
@list l7:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:36.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Symbol;}
@list l7:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:72.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l7:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:108.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l7:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:144.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l7:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:180.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l7:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:216.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l7:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:252.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l7:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:288.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l7:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:324.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l8
	{mso-list-id:1831016991;
	mso-list-template-ids:1831016991;}
@list l8:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:36.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Symbol;}
@list l8:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:72.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l8:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:108.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l8:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:144.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l8:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:180.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l8:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:216.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l8:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:252.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l8:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:288.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l8:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:324.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l9
	{mso-list-id:1980111738;
	mso-list-template-ids:1980111738;}
@list l9:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:36.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Symbol;}
@list l9:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:72.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l9:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:108.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l9:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:144.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l9:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:180.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l9:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:216.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l9:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:252.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l9:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:288.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l9:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:324.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l10
	{mso-list-id:1985810184;
	mso-list-template-ids:1985810184;}
@list l10:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:36.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Symbol;}
@list l10:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:72.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l10:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:108.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l10:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:144.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l10:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:180.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l10:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:216.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l10:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:252.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l10:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:288.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
@list l10:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-18.0pt;
	tab-stops:324.0pt;
	mso-ansi-font-size:10.0pt;
	font-family:Wingdings;}
ol
	{margin-bottom:0cm;}
ul
	{margin-bottom:0cm;}
-->
</style>
<!--[if gte mso 10]>
<style>
 /* Style Definitions */
 table.MsoNormalTable
	{mso-style-name:"Обычная таблица";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-parent:"";
	mso-padding-alt:0cm 5.4pt 0cm 5.4pt;
	mso-para-margin:0cm;
	mso-para-margin-bottom:.0001pt;
	mso-pagination:widow-orphan;
	font-size:10.0pt;
	font-family:"Calibri",sans-serif;
	mso-ascii-font-family:Calibri;
	mso-ascii-theme-font:minor-latin;
	mso-hansi-font-family:Calibri;
	mso-hansi-theme-font:minor-latin;
	mso-bidi-font-family:"Times New Roman";
	mso-bidi-theme-font:minor-bidi;}
</style>
<![endif]-->
</head>

<body lang=RU style='tab-interval:35.4pt'>
<!--StartFragment-->

<p class=MsoNormal><em><span style='font-size:11.5pt;line-height:107%;
font-family:"Roboto",serif;mso-bidi-font-family:"Times New Roman";mso-bidi-theme-font:
minor-bidi;color:#1D2125;background:white'>Согласно заданию каждая папка
монтируется при входе доменного пользователя и отключается при выходе.<o:p></o:p></span></em></p>

<h3 style='margin-top:0cm;background:white'><span style='font-family:"Roboto",serif;
color:#1D2125'>15. Сконфигурируйте веб-сервер LMS Apache<o:p></o:p></span></h3>

<h3 style='margin-top:0cm;background:white'><span style='font-family:"Roboto",serif;
color:#1D2125'>Задание:<o:p></o:p></span></h3>

<p style='margin-top:0cm;background:white'><span style='font-size:11.5pt;
font-family:"Roboto",serif;color:#1D2125'>5. Сконфигурируйте веб-сервер LMS
Apache на сервере BR-SRV:<o:p></o:p></span></p>

<ul type=disc>
 <li class=MsoNormal style='color:#1D2125;mso-margin-top-alt:auto;mso-margin-bottom-alt:
     auto;line-height:normal;mso-list:l3 level1 lfo1;tab-stops:36.0pt;
     background:white'><span style='font-size:11.5pt;font-family:"Roboto",serif'>a.
     На главной странице должен отражаться номер&nbsp;места<o:p></o:p></span></li>
 <li class=MsoNormal style='color:#1D2125;mso-margin-top-alt:auto;mso-margin-bottom-alt:
     auto;line-height:normal;mso-list:l3 level1 lfo1;tab-stops:36.0pt;
     background:white'><span style='font-size:11.5pt;font-family:"Roboto",serif'>b.
     Используйте базу данных mySQL<o:p></o:p></span></li>
 <li class=MsoNormal style='color:#1D2125;mso-margin-top-alt:auto;mso-margin-bottom-alt:
     auto;line-height:normal;mso-list:l3 level1 lfo1;tab-stops:36.0pt;
     background:white'><span style='font-size:11.5pt;font-family:"Roboto",serif'>c.
     Создайте пользователей в соответствии с таблицей<o:p></o:p></span></li>
</ul>


Пользователь | Группа
-- | --
Admin | Admin
Manager1 | Manager
Manager2 | Manager
Manager3 | Manager
User1 | WS
User2 | WS
User3 | WS
User4 | WS
User5 | TEAM
User6 | TEAM
User7 | TEAM



<h3 style='margin-top:0cm;background:white'><span style='font-family:"Roboto",serif;
color:#1D2125'>Выполнение:<o:p></o:p></span></h3>

<p style='margin-top:0cm;background:white'><span class=productname><b><span
style='font-size:11.5pt;font-family:"Roboto",serif;color:#1D2125'>Moodle</span></b></span><span
style='font-size:11.5pt;font-family:"Roboto",serif;color:#1D2125'> (модульная
объектно-ориентированная динамическая учебная среда) — это&nbsp;</span><strong><span
style='font-size:11.5pt;font-family:"Roboto",serif;mso-fareast-font-family:
"等线 Light";mso-fareast-theme-font:major-fareast;color:#1D2125'>свободная</span></strong><span
style='font-size:11.5pt;font-family:"Roboto",serif;color:#1D2125'>&nbsp;система
управления обучением.<o:p></o:p></span></p>

<p style='margin-top:0cm;background:white'><span class=productname><b><span
style='font-size:11.5pt;font-family:"Roboto",serif;color:#1D2125'>Moodle</span></b></span><span
style='font-size:11.5pt;font-family:"Roboto",serif;color:#1D2125'> относится к
классу систем управления обучением&nbsp;<acronym><span style='font-family:"Roboto",serif'>LMS</span></acronym>&nbsp;(Learning
Management System).&nbsp;<span class=productname><b>Moodle</b></span>&nbsp;— это
свободное программное обеспечение с лицензией&nbsp;</span><strong><span
style='font-size:11.5pt;font-family:"Roboto",serif;mso-fareast-font-family:
"等线 Light";mso-fareast-theme-font:major-fareast;color:#1D2125'>GPL</span></strong><span
style='font-size:11.5pt;font-family:"Roboto",serif;color:#1D2125'>, что даёт
возможность&nbsp;</span><strong><span style='font-size:11.5pt;font-family:"Roboto",serif;
mso-fareast-font-family:"等线 Light";mso-fareast-theme-font:major-fareast;
color:#1D2125'>бесплатного</span></strong><span style='font-size:11.5pt;
font-family:"Roboto",serif;color:#1D2125'>&nbsp;использования системы.<o:p></o:p></span></p>

<h3 style='margin-top:0cm;background:white'><span style='font-family:"Roboto",serif;
color:#1D2125'>BR-SRV:<o:p></o:p></span></h3>

<p style='margin-top:0cm;margin-right:0cm;margin-bottom:5.0pt;margin-left:36.0pt;
text-indent:-18.0pt;mso-list:l1 level1 lfo2;tab-stops:36.0pt;background:white'><![if !supportLists]><span
style='font-size:10.0pt;mso-bidi-font-size:11.5pt;font-family:Symbol;
mso-fareast-font-family:Symbol;mso-bidi-font-family:Symbol;color:#1D2125'><span
style='mso-list:Ignore'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]><span style='font-size:11.5pt;font-family:"Roboto",serif;
color:#1D2125'>Устанавливаем веб-сервер&nbsp;</span><strong><span
style='font-size:11.5pt;font-family:"Roboto",serif;mso-fareast-font-family:
"等线 Light";mso-fareast-theme-font:major-fareast;color:#1D2125'>Apache2</span></strong><span
style='font-size:11.5pt;font-family:"Roboto",serif;color:#1D2125'>&nbsp;и
необходимые пакеты:<o:p></o:p></span></p>

<pre style='margin-top:6.0pt;margin-right:0cm;margin-bottom:6.0pt;margin-left:
0cm;background:#F5F2F0'><code><span lang=EN-US style='font-family:Consolas;
color:black;mso-ansi-language:EN-US'>apt install -y apache* -y</span></code><span
lang=EN-US style='font-size:11.5pt;font-family:Consolas;color:black;mso-ansi-language:
EN-US'><o:p></o:p></span></pre>

<ul type=disc>
 <li class=MsoNormal style='color:#1D2125;mso-margin-top-alt:auto;mso-margin-bottom-alt:
     auto;line-height:normal;mso-list:l2 level1 lfo3;tab-stops:36.0pt;
     background:white'><span style='font-size:11.5pt;font-family:"Roboto",serif'>Устанавливаем&nbsp;<strong><span
     style='font-family:"Roboto",serif;mso-bidi-font-family:"Times New Roman";
     mso-bidi-theme-font:minor-bidi'>PHP</span></strong>&nbsp;и
     необходимые&nbsp;<strong><span style='font-family:"Roboto",serif;
     mso-bidi-font-family:"Times New Roman";mso-bidi-theme-font:minor-bidi'>модули</span></strong>:<o:p></o:p></span></li>
</ul>

<div style='mso-element:para-border-div;border:solid #FFEBE2 1.5pt;padding:
8.0pt 8.0pt 8.0pt 14.0pt;background:#FFF2EC'><pre style='margin-top:22.5pt;
margin-right:0cm;margin-bottom:22.5pt;margin-left:0cm;background:#FFF2EC;
border:none;mso-border-alt:solid #FFEBE2 1.5pt;padding:0cm;mso-padding-alt:
8.0pt 8.0pt 8.0pt 14.0pt'><code><span lang=EN-US style='font-family:Consolas;
color:black;mso-ansi-language:EN-US'>apt</span></code><code><span lang=EN-US
style='font-family:Consolas;color:black'> </span></code><code><span lang=EN-US
style='font-family:Consolas;color:black;mso-ansi-language:EN-US'>install</span></code><code><span
style='font-family:Consolas;color:black'> -</span></code><code><span
lang=EN-US style='font-family:Consolas;color:black;mso-ansi-language:EN-US'>y</span></code><code><span
lang=EN-US style='font-family:Consolas;color:black'> </span></code><code><span
lang=EN-US style='font-family:Consolas;color:black;mso-ansi-language:EN-US'>php</span></code><code><span
lang=EN-US style='font-family:Consolas;color:black'> </span></code><code><span
lang=EN-US style='font-family:Consolas;color:black;mso-ansi-language:EN-US'>php</span></code><code><span
style='font-family:Consolas;color:black'>8.2 </span></code><code><span
lang=EN-US style='font-family:Consolas;color:black;mso-ansi-language:EN-US'>php</span></code><code><span
style='font-family:Consolas;color:black'>-</span></code><code><span lang=EN-US
style='font-family:Consolas;color:black;mso-ansi-language:EN-US'>curl</span></code><code><span
lang=EN-US style='font-family:Consolas;color:black'> </span></code><code><span
lang=EN-US style='font-family:Consolas;color:black;mso-ansi-language:EN-US'>php</span></code><code><span
style='font-family:Consolas;color:black'>-</span></code><code><span lang=EN-US
style='font-family:Consolas;color:black;mso-ansi-language:EN-US'>zip</span></code><code><span
lang=EN-US style='font-family:Consolas;color:black'> </span></code><code><span
lang=EN-US style='font-family:Consolas;color:black;mso-ansi-language:EN-US'>php</span></code><code><span
style='font-family:Consolas;color:black'>-</span></code><code><span lang=EN-US
style='font-family:Consolas;color:black;mso-ansi-language:EN-US'>xml</span></code><code><span
lang=EN-US style='font-family:Consolas;color:black'> </span></code><span
lang=EN-US style='font-size:13.0pt;color:#682608;mso-ansi-language:EN-US'>libapache</span><span
style='font-size:13.0pt;color:#682608'>2-</span><span lang=EN-US
style='font-size:13.0pt;color:#682608;mso-ansi-language:EN-US'>mod</span><span
style='font-size:13.0pt;color:#682608'>-</span><span lang=EN-US
style='font-size:13.0pt;color:#682608;mso-ansi-language:EN-US'>php</span><span
lang=EN-US style='font-size:13.0pt;color:#682608'> </span><span lang=EN-US
style='font-size:13.0pt;color:#682608;mso-ansi-language:EN-US'>php</span><span
style='font-size:13.0pt;color:#682608'>-</span><span lang=EN-US
style='font-size:13.0pt;color:#682608;mso-ansi-language:EN-US'>mysql</span><span
lang=EN-US style='font-size:13.0pt;color:#682608'> </span><span lang=EN-US
style='font-size:13.0pt;color:#682608;mso-ansi-language:EN-US'>php</span><span
style='font-size:13.0pt;color:#682608'>-</span><span lang=EN-US
style='font-size:13.0pt;color:#682608;mso-ansi-language:EN-US'>mbstring</span><span
lang=EN-US style='font-size:13.0pt;color:#682608'> </span><span lang=EN-US
style='font-size:13.0pt;color:#682608;mso-ansi-language:EN-US'>php</span><span
style='font-size:13.0pt;color:#682608'>-</span><span lang=EN-US
style='font-size:13.0pt;color:#682608;mso-ansi-language:EN-US'>gd</span><span
lang=EN-US style='font-size:13.0pt;color:#682608'> </span><span lang=EN-US
style='font-size:13.0pt;color:#682608;mso-ansi-language:EN-US'>php</span><span
style='font-size:13.0pt;color:#682608'>-</span><span lang=EN-US
style='font-size:13.0pt;color:#682608;mso-ansi-language:EN-US'>intl</span><span
lang=EN-US style='font-size:13.0pt;color:#682608'> </span><span lang=EN-US
style='font-size:13.0pt;color:#682608;mso-ansi-language:EN-US'>php</span><span
style='font-size:13.0pt;color:#682608'>-</span><span lang=EN-US
style='font-size:13.0pt;color:#682608;mso-ansi-language:EN-US'>soap</span><span
style='font-size:13.0pt;color:#682608'> -</span><span lang=EN-US
style='font-size:13.0pt;color:#682608;mso-ansi-language:EN-US'>y</span><code><span
style='font-size:13.0pt;color:#682608'><o:p></o:p></span></code></pre></div>

<ul type=disc>
 <li class=MsoNormal style='color:#1D2125;mso-margin-top-alt:auto;mso-margin-bottom-alt:
     auto;line-height:normal;mso-list:l7 level1 lfo4;tab-stops:36.0pt;
     background:white'><span style='font-size:11.5pt;font-family:"Roboto",serif'>Установка
     СУБД&nbsp;<strong><span style='font-family:"Roboto",serif;mso-bidi-font-family:
     "Times New Roman";mso-bidi-theme-font:minor-bidi'>MySQL</span></strong>:<o:p></o:p></span></li>
</ul>

<pre style='margin-top:6.0pt;margin-right:0cm;margin-bottom:6.0pt;margin-left:
0cm;background:#F5F2F0'><code><span lang=EN-US style='font-family:Consolas;
color:black;mso-ansi-language:EN-US'>apt install -y mariadb-* -y</span></code><span
lang=EN-US style='font-size:11.5pt;font-family:Consolas;color:black;mso-ansi-language:
EN-US'><o:p></o:p></span></pre>

<ul type=disc>
 <li class=MsoNormal style='color:#1D2125;mso-margin-top-alt:auto;mso-margin-bottom-alt:
     auto;line-height:normal;mso-list:l4 level1 lfo5;tab-stops:36.0pt;
     background:white'><span style='font-size:11.5pt;font-family:"Roboto",serif'>Включаем
     и добавляем в автозагрузку&nbsp;<strong><span style='font-family:"Roboto",serif;
     mso-bidi-font-family:"Times New Roman";mso-bidi-theme-font:minor-bidi'>MySQL</span></strong>:<o:p></o:p></span></li>
</ul>

<pre style='margin-top:6.0pt;margin-right:0cm;margin-bottom:6.0pt;margin-left:
0cm;background:#F5F2F0'><code><span lang=EN-US style='font-family:Consolas;
color:black;mso-ansi-language:EN-US'>systemctl enable --now mariadb<o:p></o:p></span></code></pre><pre
style='margin-top:6.0pt;margin-right:0cm;margin-bottom:6.0pt;margin-left:0cm;
background:#F5F2F0'><code><span lang=EN-US style='font-family:Consolas;
color:black;mso-ansi-language:EN-US'>systemctl enable --now apache2</span></code><span
lang=EN-US style='font-family:Consolas;color:black;mso-ansi-language:EN-US'><o:p></o:p></span></pre>

<ul type=disc>
 <li class=MsoNormal style='color:#1D2125;mso-margin-top-alt:auto;mso-margin-bottom-alt:
     auto;line-height:normal;mso-list:l0 level1 lfo6;tab-stops:36.0pt;
     background:white'><span style='font-size:11.5pt;font-family:"Roboto",serif'>Подключаемся
     к&nbsp;<strong><span style='font-family:"Roboto",serif;mso-bidi-font-family:
     "Times New Roman";mso-bidi-theme-font:minor-bidi'>MySQL</span></strong>,
     создаём&nbsp;<strong><span style='font-family:"Roboto",serif;mso-bidi-font-family:
     "Times New Roman";mso-bidi-theme-font:minor-bidi'>базу данных</span></strong>&nbsp;и&nbsp;<strong><span
     style='font-family:"Roboto",serif;mso-bidi-font-family:"Times New Roman";
     mso-bidi-theme-font:minor-bidi'>пользователя</span></strong>:<o:p></o:p></span></li>
 <ul type=circle>
  <li class=MsoNormal style='color:#1D2125;mso-margin-top-alt:auto;mso-margin-bottom-alt:
      auto;line-height:normal;mso-list:l0 level2 lfo6;tab-stops:72.0pt;
      background:white'><span style='font-size:11.5pt;font-family:"Roboto",serif'>имя
      базы даных - &quot;<strong><span style='font-family:"Roboto",serif;
      mso-bidi-font-family:"Times New Roman";mso-bidi-theme-font:minor-bidi'>moodle</span></strong>&quot;;<o:p></o:p></span></li>
  <li class=MsoNormal style='color:#1D2125;mso-margin-top-alt:auto;mso-margin-bottom-alt:
      auto;line-height:normal;mso-list:l0 level2 lfo6;tab-stops:72.0pt;
      background:white'><span style='font-size:11.5pt;font-family:"Roboto",serif'>имя
      пользователя - &quot;<strong><span style='font-family:"Roboto",serif;
      mso-bidi-font-family:"Times New Roman";mso-bidi-theme-font:minor-bidi'>moodle</span></strong>&quot;,
      пароль &quot;<strong><span style='font-family:"Roboto",serif;mso-bidi-font-family:
      "Times New Roman";mso-bidi-theme-font:minor-bidi'>moodle</span></strong>&quot;;<o:p></o:p></span></li>
 </ul>
</ul>

<pre style='margin-top:6.0pt;margin-right:0cm;margin-bottom:6.0pt;margin-left:
0cm;background:#F5F2F0'><code><span lang=EN-US style='font-family:Consolas;
color:black;mso-ansi-language:EN-US'>mysql</span></code><span lang=EN-US
style='font-size:11.5pt;font-family:Consolas;color:black;mso-ansi-language:
EN-US'><o:p></o:p></span></pre><pre style='margin-top:6.0pt;margin-right:0cm;
margin-bottom:6.0pt;margin-left:0cm;background:#F5F2F0'><code><span lang=EN-US
style='font-family:Consolas;color:black;mso-ansi-language:EN-US'>&gt; CREATE DATABASE moodle DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;<o:p></o:p></span></code></pre><pre
style='margin-top:6.0pt;margin-right:0cm;margin-bottom:6.0pt;margin-left:0cm;
background:#F5F2F0'><code><span lang=EN-US style='font-family:Consolas;
color:black;mso-ansi-language:EN-US'>&gt; CREATE USER 'moodle'@'localhost' IDENTIFIED BY 'moodle';<o:p></o:p></span></code></pre><pre
style='margin-top:6.0pt;margin-right:0cm;margin-bottom:6.0pt;margin-left:0cm;
background:#F5F2F0'><code><span lang=EN-US style='font-family:Consolas;
color:black;mso-ansi-language:EN-US'>&gt; GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,CREATE TEMPORARY TABLES,DROP,INDEX,ALTER ON moodle.* </span></code><code><span
style='font-family:Consolas;color:black'>TO 'moodle'@'localhost';<o:p></o:p></span></code></pre><pre
style='margin-top:6.0pt;margin-right:0cm;margin-bottom:6.0pt;margin-left:0cm;
background:#F5F2F0'><code><span style='font-family:Consolas;color:black'>&gt; EXIT;</span></code><span
style='font-size:11.5pt;font-family:Consolas;color:black'><o:p></o:p></span></pre>

<ul type=disc>
 <li class=MsoNormal style='color:#1D2125;mso-margin-top-alt:auto;mso-margin-bottom-alt:
     auto;line-height:normal;mso-list:l5 level1 lfo7;tab-stops:36.0pt;
     background:white'><span style='font-size:11.5pt;font-family:"Roboto",serif'>Устанавливаем&nbsp;<strong><span
     style='font-family:"Roboto",serif;mso-bidi-font-family:"Times New Roman";
     mso-bidi-theme-font:minor-bidi'>git</span></strong>, чтобы можно было
     скачать проект&nbsp;<strong><span style='font-family:"Roboto",serif;
     mso-bidi-font-family:"Times New Roman";mso-bidi-theme-font:minor-bidi'>Moodle</span></strong>:<o:p></o:p></span></li>
</ul>

<pre style='margin-top:6.0pt;margin-right:0cm;margin-bottom:6.0pt;margin-left:
0cm;background:#F5F2F0'><code><span style='font-family:Consolas;color:black'>apt install -y git</span></code><span
style='font-size:11.5pt;font-family:Consolas;color:black'><o:p></o:p></span></pre>

<ul type=disc>
 <li class=MsoNormal style='color:#1D2125;mso-margin-top-alt:auto;mso-margin-bottom-alt:
     auto;line-height:normal;mso-list:l9 level1 lfo8;tab-stops:36.0pt;
     background:white'><span style='font-size:11.5pt;font-family:"Roboto",serif'>Загружаем&nbsp;<strong><span
     style='font-family:"Roboto",serif;mso-bidi-font-family:"Times New Roman";
     mso-bidi-theme-font:minor-bidi'>код</span></strong>&nbsp;проекта&nbsp;<strong><span
     style='font-family:"Roboto",serif;mso-bidi-font-family:"Times New Roman";
     mso-bidi-theme-font:minor-bidi'>Moodle</span></strong>:<o:p></o:p></span></li>
</ul>

<pre style='margin-top:6.0pt;margin-right:0cm;margin-bottom:6.0pt;margin-left:
0cm;background:#F5F2F0'><code><span lang=EN-US style='font-family:Consolas;
color:black;mso-ansi-language:EN-US'>git clone git://git.moodle.org/moodle.git</span></code><span
lang=EN-US style='font-size:11.5pt;font-family:Consolas;color:black;mso-ansi-language:
EN-US'><o:p></o:p></span></pre>

<ul type=disc>
 <li class=MsoNormal style='color:#1D2125;mso-margin-top-alt:auto;mso-margin-bottom-alt:
     auto;line-height:normal;mso-list:l10 level1 lfo9;tab-stops:36.0pt;
     background:white'><span style='font-size:11.5pt;font-family:"Roboto",serif'>Переходим
     в загруженный каталог&nbsp;<strong><span style='font-family:"Roboto",serif;
     mso-bidi-font-family:"Times New Roman";mso-bidi-theme-font:minor-bidi'>moodle</span></strong>:<o:p></o:p></span></li>
</ul>

<pre style='margin-top:6.0pt;margin-right:0cm;margin-bottom:6.0pt;margin-left:
0cm;background:#F5F2F0'><code><span style='font-family:Consolas;color:black'>cd moodle</span></code><span
style='font-size:11.5pt;font-family:Consolas;color:black'><o:p></o:p></span></pre>

<ul type=disc>
 <li class=MsoNormal style='color:#1D2125;mso-margin-top-alt:auto;mso-margin-bottom-alt:
     auto;line-height:normal;mso-list:l6 level1 lfo10;tab-stops:36.0pt;
     background:white'><span style='font-size:11.5pt;font-family:"Roboto",serif'>Извлекаем&nbsp;<strong><span
     style='font-family:"Roboto",serif;mso-bidi-font-family:"Times New Roman";
     mso-bidi-theme-font:minor-bidi'>список</span></strong>&nbsp;<strong><span
     style='font-family:"Roboto",serif;mso-bidi-font-family:"Times New Roman";
     mso-bidi-theme-font:minor-bidi'>каждой</span></strong>&nbsp;доступной&nbsp;<strong><span
     style='font-family:"Roboto",serif;mso-bidi-font-family:"Times New Roman";
     mso-bidi-theme-font:minor-bidi'>ветви</span></strong>:<o:p></o:p></span></li>
</ul>

<pre style='margin-top:6.0pt;margin-right:0cm;margin-bottom:6.0pt;margin-left:
0cm;background:#F5F2F0'><code><span style='font-family:Consolas;color:black'>git branch -a</span></code><span
style='font-size:11.5pt;font-family:Consolas;color:black'><o:p></o:p></span></pre>

<ul type=disc>
 <li class=MsoNormal style='color:#1D2125;mso-margin-top-alt:auto;mso-margin-bottom-alt:
     auto;line-height:normal;mso-list:l8 level1 lfo11;tab-stops:36.0pt;
     background:white'><span style='font-size:11.5pt;font-family:"Roboto",serif'>Сообщаем&nbsp;<strong><span
     style='font-family:"Roboto",serif;mso-bidi-font-family:"Times New Roman";
     mso-bidi-theme-font:minor-bidi'>git</span></strong>, какую ветку
     отслеживать или использовать:<o:p></o:p></span></li>
</ul>

<!--EndFragment-->
</body>

</html>

![image](https://github.com/shiraorie/demo2024/assets/170707279/a6e0fef3-d081-41c1-953d-d8626ab98f38)

git branch --track MOODLE_403_STABLE origin/MOODLE_403_STABLE
•	проверяем:
git checkout MOODLE_403_STABLE

![image](https://github.com/shiraorie/demo2024/assets/170707279/b1822e26-0a46-42ed-b0de-a249af282c42)

•	Копируем локальный репозиторий в /var/www/html/:
cd ../
cp -R moodle /var/www/html/
•	Создаём необходимую структуру каталагов для корректной установки и работы Moodle:
mkdir /var/moodledata
chown -R www-data /var/moodledata
chmod -R 777 /var/moodledata
chmod -R 0755 /var/www/html/moodle
chown -R www-data:www-data /var/www/html/moodle
•	Описываем конфигурационный файл для веб-сервера Apache:
Nano /etc/apache2/sites-available/moodle.conf


![image](https://github.com/shiraorie/demo2024/assets/170707279/b58dfad6-5fc6-4703-8bcd-806477ed1038)

где:
ServerName - основное имя домена
ServerAlias - дополнительное имя, по которому будет доступен сайт
DocumentRoot - путь до проекта для этого домена
AllowOverride All - когда сервер находит .htaccess файл (как определено AccessFileName) ему необходимо знать какие директивы, объявленные в том файле могут отменять ранее утановленную информацию доступа. Эта директива может быть установлена в None, т.е. чтобы сервер не читал файл .htaccess. Если она установленна в All - сервер будет допускать все директивы .htaccess файла.
Options -Indexes +FollowSymLinks - означает, что если каталог является символьной ссылкой, перейдите по ссылке
•	Создаём символьную ссылку из sites-available на sites-enabled:
ln -s /etc/apache2/sites-available/moodle.conf /etc/sites-enabled/
•	Проверяем синтаксис файла виртуального хоста:
apachectl configtest

![image](https://github.com/shiraorie/demo2024/assets/170707279/3fca823a-df67-4b76-a0d7-21f786bdfd00)

•	Правим количество входных переменных, которые могут быть приняты в одном запросе, для работы Moodle - необходимо 5000, а значение в php.ini по умолчанию 1000:
sed -i "s/;max_input_vars = 1000/max_input_vars = 5000/g" /etc/php/8.0/apache2/php.ini

![image](https://github.com/shiraorie/demo2024/assets/170707279/98c2c4a3-bb02-4a80-bdc3-f89338ed7556)

После можно переходить в браузер для установки Moodle по http://<IP | domain-name>/install.php
HQ-R:
•	В выбранном ранее протоколе динамической маршрутизации, в данном случае это OSPF - анонсируем сеть временного подключения:
Для IPv4 

![image](https://github.com/shiraorie/demo2024/assets/170707279/50dda30f-246b-465c-81f7-c37dace78358)

Проверяем:
CLI:
•	связность с BR-SRV:

![image](https://github.com/shiraorie/demo2024/assets/170707279/df4d1379-9715-44d4-8f44-5fde294a50a8)

•	добавляем запись в файл /etc/hosts:
o	для обращения в Moodle по имени, можно также на HQ-SRV в DNS сервере добавить запись типа CNAME для BR-SRV, за место использования файла /etc/hosts:
•	su -
•	echo 192.168.200.2 moodle.demo.prof moodle >> /etc/hosts
•	Установка Moodle через веб-интерфейс:
o	Открываем firefox переходим на http://moodle.demo.prof - выбираем Язык - нажимаем Далее:

![image](https://github.com/shiraorie/demo2024/assets/170707279/7309ea47-b8ad-46e0-8a19-106b98e49eee)

•	Подтверждаем пути - правим Каталог данных (в соответствии с созданной ранее директорией) - нажимаем Далее:

![image](https://github.com/shiraorie/demo2024/assets/170707279/08db3534-4ac5-4174-8406-4bde41b76f47)

•	Выбираем драйвер баз данных MariaDB - нажимаем Далее:

![image](https://github.com/shiraorie/demo2024/assets/170707279/fb115237-f99c-4a5f-8116-5be1c22db8f7)

•	Заполняем параметры ранее созданной Базы данных - пользователя БД, пароль и порт:

![image](https://github.com/shiraorie/demo2024/assets/170707279/6c736c35-d5af-4b21-a974-10ee48abecfb)

•	нажимаем Продолжить:

![image](https://github.com/shiraorie/demo2024/assets/170707279/c412fa2b-997d-4232-a9c7-5cfa946e6f51)

•	Нажимаем Продолжить:
o	к настройке HTTPS можно вернуться после настройки Центра Сертификации

![image](https://github.com/shiraorie/demo2024/assets/170707279/5010b9eb-1290-4681-a6a5-a8a1efc6aff0)

•	заполняем необходимые сведения и нажимаем Обновить профиль:

![image](https://github.com/shiraorie/demo2024/assets/170707279/bb9dc0d0-ff7d-4f4d-8169-5066abcc12c1)

![image](https://github.com/shiraorie/demo2024/assets/170707279/55a88353-5c33-4852-a771-3b74cb5b3025)

Заполняем необходимые сведения и нажимаем Сохранить изменения

![image](https://github.com/shiraorie/demo2024/assets/170707279/bfd1f3fa-adea-46d8-8663-59a452547c87)

![image](https://github.com/shiraorie/demo2024/assets/170707279/97d01d75-c89b-40bf-9a51-5c0b724ec0d9)

•	Создаём необходимых пользователей и групп - переходим на вкладку Администрирование:

![image](https://github.com/shiraorie/demo2024/assets/170707279/3623e652-386f-4745-b4f3-9619d4e27128)

•	Создаём необходимых пользователей и групп - переходим на вкладку Администрирование:

![image](https://github.com/shiraorie/demo2024/assets/170707279/4b86f017-a024-4ceb-9894-92bc0904f062)

![image](https://github.com/shiraorie/demo2024/assets/170707279/705450cb-7eb3-4cb2-978f-dff038c4afb7)

•	Нажимаем Добавить глобальную группу

![image](https://github.com/shiraorie/demo2024/assets/170707279/6bd58a9c-4df9-48b2-b14b-8275714061a4)

•	Даём название в соответствие с таблицей:

![image](https://github.com/shiraorie/demo2024/assets/170707279/9b2740ee-975c-4bbd-8b23-f6a51952dfae)

•	Аналогичным образом создаём и другие группы, после чего проверяем:

![image](https://github.com/shiraorie/demo2024/assets/170707279/b0a2ac8e-8a26-4f74-8666-ee2ffc94dad1)

•	Создаём пользователей - выбираем Список пользователей:

![image](https://github.com/shiraorie/demo2024/assets/170707279/5951e8d5-861c-4ed7-a786-be95d9a98761)

•	Нажимаем Добавить пользователя:

![image](https://github.com/shiraorie/demo2024/assets/170707279/dd782305-3f20-48b9-8ed5-bb4a041e189d)

•	Заполняем необходимые сведения - нажимаем Создать пользователя:

![image](https://github.com/shiraorie/demo2024/assets/170707279/e4d77dcd-952f-44dd-a95e-04774fdd6bae)

•	Аналогичным образом создаём и других пользователей, после чего проверяем:

![image](https://github.com/shiraorie/demo2024/assets/170707279/99fe6deb-0813-474e-a4f4-46f44179b266)

•	Добавление пользователей в соответствующие группы:

![image](https://github.com/shiraorie/demo2024/assets/170707279/59d0c490-e755-4e65-83aa-fb2a3ef7946d)

![image](https://github.com/shiraorie/demo2024/assets/170707279/784d33c9-f086-4f3e-879f-4847f59fa5d7)

Аналогичным образом и для всех остальных

![image](https://github.com/shiraorie/demo2024/assets/170707279/ae9a3449-02dd-4f29-8612-a0c9177e99bf)

Запустите сервис MediaWiki используя docker
Задание:
6. Запустите сервис MediaWiki используя docker на сервере HQ-SRV.
•	a. Установите Docker и Docker Compose.
•	b. Создайте в домашней директории пользователя файл wiki.yml для приложения MediaWiki:
o	i. Средствами docker compose должен создаваться стек контейнеров с приложением MediaWiki и базой данных
o	ii. Используйте два сервиса; 
o	iii. Основной контейнер MediaWiki должен называться wiki и использовать образ mediawiki;
o	iv. Файл LocalSettings.php с корректными настройками должен находиться в домашней папке пользователя и автоматически монтироваться в образ;
o	v. Контейнер с базой данных должен называться db и использовать образ mysql;
o	vi. Он должен создавать базу с названием mediawiki, доступную по стандартному порту, для пользователя wiki с паролем DEP@ssw0rd;
o	vii. База должна храниться в отдельном volume с названием dbvolume.
MediaWiki должна быть доступна извне через порт 8080.
Выполнение:
HQ-SRV:
•	 Установка docker и docker-compose:

apt install -y docker.io docker-compose

•	Включаем и добавляем в автозагрузку службу docker:

systemctl enable --now docker.service

Сделаем обманку

![image](https://github.com/shiraorie/demo2024/assets/170707279/1f5d3d55-28ce-47b2-aa5b-c2ac956618fd)

![image](https://github.com/shiraorie/demo2024/assets/170707279/8ebe9c9a-0f06-48c2-9e76-53a5d5be28ca)

Рестартаем докер, если вам повезет то все будет ок, ну а если нет, то хвали вас аллах

•	В домашней директории пользователя root создаём файл wiki.yml со следующим содержимым:

nano ~/wiki.yml

![image](https://github.com/shiraorie/demo2024/assets/170707279/66ebd90e-a198-41b2-95ad-d895721bef97)

где:
services — основной раздел, где мы будем создавать и описывать наши сервисы (контейнеры docker). В данном примере сервиса два: MediaWiki - для приложения mediawiki и database - для базы данных;
container_name — имя, которое получит созданный контейнер;
image — имя образа, который будет использоваться для создания контейнера;
restart — поведения контейнера при падении;
ports (внешняя публикация). С помощью данной опции мы можем указывать, на каких портах должен слушать контейнер и на какие порты должны пробрасываться запросы
environment — задаем переменные окружения;
volumes - проброс папок;
links - ссылайтесь на контейнеры в другом сервисе. Укажите либо имя сервиса, либо псевдоним ссылки (SERVICE:ALIAS), либо просто имя сервиса.
apt install –y mariadb-*

P.S.
После первоначальной настройки через Web-интерфейс с CLI загрузите LocalSettings.php в тот же каталог, что и эта wiki.yml и раскомментируйте следующую строку "# - ./LocalSettings.php:/var/www/html/LocalSettings.php" и используйте docker-compose для перезапуска службы mediawiki

•	Чтобы отдельный volume для хранения базы данных имел правильное имя - создаём его средствами docker:

docker volume create dbvolume
•	Выполняем сборку и запуск стека контейнеров с приложением MediaWiki и базой данных описанных в файле wiki.yml:

docker-compose -f wiki.yml up -d

Проверяем:

![image](https://github.com/shiraorie/demo2024/assets/170707279/b931ce8c-acf2-404f-8ef4-8f83dbb135f1)

![image](https://github.com/shiraorie/demo2024/assets/170707279/d341427f-ae73-4171-bbc6-7b70f04913c7)

MediaWiki должна быть доступна извне через порт 8080
HQ-R:
•	добавляем проброс порта 8080 при обращение на внешний интерфейс (ens33) на порт 8080 HQ-SRV:
o	через выбранный брандмауэр на моменте настройки NAT и проброса порта для SSH:

![image](https://github.com/shiraorie/demo2024/assets/170707279/ab13db73-8cb7-4b04-9bce-c528ffb88eb7)

/etc/nftables
после можно переходить в браузер для дальнейшей установки MediaWiki.
CLI:
•	добавляем запись в файл /etc/hosts:
o	для обращения к MediaWiki по имени, можно также на HQ-SRV в DNS сервере добавить запись типа CNAME для HR-R, за место использования файла /etc/hosts:
su -
echo 11.11.11.11 mediawiki.demo.prof mediawiki >> /etc/hosts
•	Переходим в браузер http://mediawiki.demo.first:8080/ для продолжения установки через веб-интерфейс - нажимаем set up the wiki:

![image](https://github.com/shiraorie/demo2024/assets/170707279/a414fbde-ed4e-414a-8960-4dde4eb07787)

•	Выбираем необходимый Язык - нажимаем Далее:

![image](https://github.com/shiraorie/demo2024/assets/170707279/41a570eb-1b45-4b2c-b4a1-a41d6111aa50)

•	После успешной проверки внешней среды - нажимаем Далее:

![image](https://github.com/shiraorie/demo2024/assets/170707279/1dafbc22-d620-41c4-87e8-4117b61a7c7b)

•	Заполняем параметры подключение к Базе Данных в соответствие с заданными переменными окружения в wiki.yml, которые соответствуют требованиям задания:

![image](https://github.com/shiraorie/demo2024/assets/170707279/816c34b8-ad27-4483-9f51-0f8f659c8705)

•	Заполняем необходимые сведения:

![image](https://github.com/shiraorie/demo2024/assets/170707279/aac1a748-bfbd-4855-88d7-3677f5066f04)

![image](https://github.com/shiraorie/demo2024/assets/170707279/7615f6a4-980b-4ca8-a866-0e5004353fe1)

![image](https://github.com/shiraorie/demo2024/assets/170707279/072f684f-eca8-446c-8299-cfd06071e23a)

![image](https://github.com/shiraorie/demo2024/assets/170707279/a7f7791b-5c68-4659-876e-07fc5d157b80)

•	После чего будет автоматически скачен файл LocalSettings.php - который необходимо передать на HQ-SRV в домашнюю директорию пользователя root туда же где лежим wiki.yml:

![image](https://github.com/shiraorie/demo2024/assets/170707279/4199399a-5acb-47d9-ab64-7c8d096597f4)

•	так как доступ с CLI по ssh до HQ-SRV - ограничен, передадим данный файл сперва на BR-R, т.к. на HQ-R - настроен проброс порта на HQ-SRV:
systemctl enable --now sshd
BR-R:
•	Забираем файл LocalSettings.php с CLI:
scp user@33.33.33.33:~/Загрузки/LocalSettings.php ./

![image](https://github.com/shiraorie/demo2024/assets/170707279/6ac7e0b9-3dbe-4e19-b787-00639548a98e)

•	Передаём его на HQ-SRV:
scp LocalSettings.php admin@11.11.11.11:/tmp
HQ-SRV:
•	Проверяем:

![image](https://github.com/shiraorie/demo2024/assets/170707279/9aa9a4dd-cbc8-4431-91f0-bfa547c70831)

•	Перемещаем в домашнюю директорию пользователя root:
mv /tmp/LocalSettings.php ~/

![image](https://github.com/shiraorie/demo2024/assets/170707279/aa2ae829-95a3-4dbc-a483-cd6392f9479e)

•	Раскомментируем строку в файле wiki.yml:
nano wiki.yml

![image](https://github.com/shiraorie/demo2024/assets/170707279/6323d97d-9304-4d8d-b3e3-05f4ee719e8d)

Перезапускаем сервисы средствами docker-compose:
docker-compose -f wiki.yml stop
docker-compose -f wiki.yml up -d

![image](https://github.com/shiraorie/demo2024/assets/170707279/78108b14-62fb-4dcd-aea1-531d8fae40a4)

CLI:
•	Проверяем доступ к [http://mediawiki.demo.first:808](http://mediawiki.demo.first:8080/)0

![image](https://github.com/shiraorie/demo2024/assets/170707279/771b0480-6d41-4cbd-b1f3-acda32facfdc)

•	вход из под пользователя wiki с паролем DEP@ssw0rd:

![image](https://github.com/shiraorie/demo2024/assets/170707279/3c3571df-b0ee-4ab2-91b3-ffd41ed80e54)

![image](https://github.com/shiraorie/demo2024/assets/170707279/b3dc15d8-b341-4424-8193-2d854902a4ba)

УРА МОЛОДЦЫ