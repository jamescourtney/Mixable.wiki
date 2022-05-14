Mixable is an XML merge, validation, and codegen tool. Most services define a "base" configuration file, and then apply environment specific overrides on top of that. Mixable aims to make this easy by automating the XML merge and codegen process.

To get started with Mixable, the first step is to define a template. This is your "base" file. A mixable Template looks like this:

```xml
<Settings xmlns:mx="https://github.com/jamescourtney/mixable">
  <!-- All Mixable files have a Metadata node. This tells Mixable what to do
       when processing the file. Template files simply contain codegen instructions -->
  <mx:Metadata>
    <!-- Optional settings for C#. The output file is relative to the location of the template XML file. -->
    <CSharp>
      <NamespaceName>MyNamespace</NamespaceName>
      <OutputFile>../Parser.cs</OutputFile>
      <Enabled>true</Enabled>
    </CSharp>

    <!-- Optional settings for Python (node optional). The output file is relative to the location of the template XML file. -->
    <Python>
      <Outputfile>../Parser.py</OutputFile>
      <Enabled>true</Enabled>
    </Python>
  </mx:Metadata>

  <!-- Mixable infers this to be a list of integers. -->
  <SimpleList>
    <Item>1</Item>
    <Item>2</Item>
    <Item>3</Item>
  </SimpleList>
  
  <Mapping>
    <A>string</A>
    <B>1</B>
    <C>
      <C>2.0</C>
    </C>
    <D>true</D>
  </Mapping>
</Settings>
``` 

Once you have a template, you can override it with Override files. These can change some or all properties in template.
```xml
<Settings xmlns:mx="https://github.com/jamescourtney/mixable">
  <!-- All Mixable files have a Metadata node. This tells Mixable what to do
       when processing the file. Override files contain a base file and optionally
       an output XML file for the merged data -->
  <mx:Metadata>
    <BaseFile>Template.mxml</BaseFile>
    <MergedXmlFile>Override.merged.xml</MergedXmlFile>
  </mx:Metadata>

  <!-- Using ListMerge=Replace overrides all the elements in this list from the parent -->
  <SimpleList mx:ListMerge="Replace">
    <Item>4</Item>
  </SimpleList>
  
  <Mapping>
    <A>blah</A>
    <C>
      <C>3.14159</C>
    </C>
  </Mapping>
</Settings>
``` 