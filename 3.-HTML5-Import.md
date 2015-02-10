With a little effort it is now possible to import html files with the link tag.

Example:

Java:
```java
	@Override
	public void renderHead(IHeaderResponse response)
	{
		super.renderHead(response);
		response.render(CssHeaderItem.forImportUrl(
		getRequestCycle().urlFor(TestPage.class,null).toString()));
	}
```
Updated version with MetaDataHeaderItem:

Java:
```java
	@Override
	public void renderHead(IHeaderResponse response)
	{
		super.renderHead(response);
		response.render(MetaDataHeaderItem.forImportLinkTag(TestPage.class));
	}
```

Further information: 
* http://www.html5rocks.com/en/tutorials/webcomponents/imports/
* http://w3c.github.io/webcomponents/spec/imports/

~~Implementation in the Wicket core project requested:~~
* ~~https://issues.apache.org/jira/browse/WICKET-5802~~

Integrated:
* https://github.com/apache/wicket/commit/bf662852eb35f623e4c90b2b2d11334a956b1159 (Wicket 7.0.0-M5)
* https://github.com/apache/wicket/commit/602f363969e57b13a0e611d48fcf2652209403e3 (Wicket 6.19.0)
* CSSHeaderItem will be untouched
* To use the HTML5 Import the methods are implemented in the HtmlImportHeaderItem instead of MetaDataHeaderItem