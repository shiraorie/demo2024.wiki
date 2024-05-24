DEMO2024

Первым шагом нам необходимо разобраться, сконфигурировать виртуальные коммутаторы. Те самые vmbrN, к которым вы так привыкли. Взгляните на схему

![image](https://github.com/shiraorie/demo2024/assets/170707279/10e5478f-9e5a-4f3a-9774-76e2ecfd74c3)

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
o	аналогичные действия выполняем и для интерфейса "ens35"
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
•	Переходим к редактированию временного соединения и в качестве DNS-сервера прописываем адрес HQ-SRV, а также указываем поисковый домен:



