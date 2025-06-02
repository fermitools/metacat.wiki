<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<html><head><title>Python: module webapi</title>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
</head><body bgcolor="#f0f0f8">

<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="heading">
<tr bgcolor="#7799ee">
<td valign=bottom>&nbsp;<br>
<font color="#ffffff" face="helvetica, arial">&nbsp;<br><big><big><strong>webapi</strong></big></big></font></td
><td align=right valign=bottom
><font color="#ffffff" face="helvetica, arial"><a href=".">index</a><br><a href="file:/home/mengel/co/github/metacat/metacat/webapi/webapi.py">/home/mengel/co/github/metacat/metacat/webapi/webapi.py</a></font></td></tr></table>
    <p></p>
<p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#aa55cc">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#ffffff" face="helvetica, arial"><big><strong>Modules</strong></big></font></td></tr>
    
<tr><td bgcolor="#aa55cc"><tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</tt></td><td>&nbsp;</td>
<td width="100%"><table width="100%" summary="list"><tr><td width="25%" valign=top><a href="fnmatch.html">fnmatch</a><br>
<a href="json.html">json</a><br>
</td><td width="25%" valign=top><a href="os.html">os</a><br>
<a href="random.html">random</a><br>
</td><td width="25%" valign=top><a href="requests.html">requests</a><br>
<a href="sys.html">sys</a><br>
</td><td width="25%" valign=top><a href="time.html">time</a><br>
</td></tr></table></td></tr></table><p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ee77aa">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#ffffff" face="helvetica, arial"><big><strong>Classes</strong></big></font></td></tr>
    
<tr><td bgcolor="#ee77aa"><tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</tt></td><td>&nbsp;</td>
<td width="100%"><dl>
<dt><font face="helvetica, arial"><a href="builtins.html#Exception">builtins.Exception</a>(<a href="builtins.html#BaseException">builtins.BaseException</a>)
</font></dt><dd>
<dl>
<dt><font face="helvetica, arial"><a href="webapi.html#MCError">MCError</a>
</font></dt><dd>
<dl>
<dt><font face="helvetica, arial"><a href="webapi.html#WebAPIError">WebAPIError</a>
</font></dt><dd>
<dl>
<dt><font face="helvetica, arial"><a href="webapi.html#AlreadyExistsError">AlreadyExistsError</a>
</font></dt><dt><font face="helvetica, arial"><a href="webapi.html#BadRequestError">BadRequestError</a>
</font></dt><dt><font face="helvetica, arial"><a href="webapi.html#InvalidArgument">InvalidArgument</a>
</font></dt><dt><font face="helvetica, arial"><a href="webapi.html#InvalidMetadataError">InvalidMetadataError</a>
</font></dt><dt><font face="helvetica, arial"><a href="webapi.html#NotFoundError">NotFoundError</a>
</font></dt><dt><font face="helvetica, arial"><a href="webapi.html#PermissionDeniedError">PermissionDeniedError</a>
</font></dt><dt><font face="helvetica, arial"><a href="webapi.html#ServerReportedError">ServerReportedError</a>
</font></dt></dl>
</dd>
</dl>
</dd>
</dl>
</dd>
<dt><font face="helvetica, arial"><a href="builtins.html#object">builtins.object</a>
</font></dt><dd>
<dl>
<dt><font face="helvetica, arial"><a href="webapi.html#HTTPClient">HTTPClient</a>
</font></dt><dd>
<dl>
<dt><font face="helvetica, arial"><a href="webapi.html#MetaCatClient">MetaCatClient</a>(<a href="webapi.html#HTTPClient">HTTPClient</a>, <a href="metacat.common.auth_client.html#TokenAuthClientMixin">metacat.common.auth_client.TokenAuthClientMixin</a>)
</font></dt></dl>
</dd>
</dl>
</dd>
</dl>
 <p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ffc8d8">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#000000" face="helvetica, arial"><a name="AlreadyExistsError">class <strong>AlreadyExistsError</strong></a>(<a href="webapi.html#WebAPIError">WebAPIError</a>)</font></td></tr>
    
<tr bgcolor="#ffc8d8"><td rowspan=2><tt>&nbsp;&nbsp;&nbsp;</tt></td>
<td colspan=2><tt><a href="#AlreadyExistsError">AlreadyExistsError</a>(url,&nbsp;response=None,&nbsp;message=None)<br>
&nbsp;<br>
<br>&nbsp;</tt></td></tr>
<tr><td>&nbsp;</td>
<td width="100%"><dl><dt>Method resolution order:</dt>
<dd><a href="webapi.html#AlreadyExistsError">AlreadyExistsError</a></dd>
<dd><a href="webapi.html#WebAPIError">WebAPIError</a></dd>
<dd><a href="webapi.html#MCError">MCError</a></dd>
<dd><a href="builtins.html#Exception">builtins.Exception</a></dd>
<dd><a href="builtins.html#BaseException">builtins.BaseException</a></dd>
<dd><a href="builtins.html#object">builtins.object</a></dd>
</dl>
<hr>
Data and other attributes defined here:<br>
<dl><dt><strong>Headline</strong> = 'Object already exists'</dl>

<hr>
Methods inherited from <a href="webapi.html#WebAPIError">WebAPIError</a>:<br>
<dl><dt><a name="AlreadyExistsError-__init__"><strong>__init__</strong></a>(self, url, response=None, message=None)</dt><dd><tt>Initialize&nbsp;self.&nbsp;&nbsp;See&nbsp;help(type(self))&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<dl><dt><a name="AlreadyExistsError-__str__"><strong>__str__</strong></a>(self)</dt><dd><tt>Return&nbsp;str(self).</tt></dd></dl>

<dl><dt><a name="AlreadyExistsError-json"><strong>json</strong></a>(self)</dt></dl>

<hr>
Data descriptors inherited from <a href="webapi.html#MCError">MCError</a>:<br>
<dl><dt><strong>__weakref__</strong></dt>
<dd><tt>list&nbsp;of&nbsp;weak&nbsp;references&nbsp;to&nbsp;the&nbsp;object&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
<hr>
Static methods inherited from <a href="builtins.html#Exception">builtins.Exception</a>:<br>
<dl><dt><a name="AlreadyExistsError-__new__"><strong>__new__</strong></a>(*args, **kwargs)<font color="#909090"><font face="helvetica, arial"> from <a href="builtins.html#type">builtins.type</a></font></font></dt><dd><tt>Create&nbsp;and&nbsp;return&nbsp;a&nbsp;new&nbsp;<a href="builtins.html#object">object</a>.&nbsp;&nbsp;See&nbsp;help(type)&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<hr>
Methods inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><a name="AlreadyExistsError-__delattr__"><strong>__delattr__</strong></a>(self, name, /)</dt><dd><tt>Implement&nbsp;delattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="AlreadyExistsError-__getattribute__"><strong>__getattribute__</strong></a>(self, name, /)</dt><dd><tt>Return&nbsp;getattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="AlreadyExistsError-__reduce__"><strong>__reduce__</strong></a>(...)</dt><dd><tt>Helper&nbsp;for&nbsp;pickle.</tt></dd></dl>

<dl><dt><a name="AlreadyExistsError-__repr__"><strong>__repr__</strong></a>(self, /)</dt><dd><tt>Return&nbsp;repr(self).</tt></dd></dl>

<dl><dt><a name="AlreadyExistsError-__setattr__"><strong>__setattr__</strong></a>(self, name, value, /)</dt><dd><tt>Implement&nbsp;setattr(self,&nbsp;name,&nbsp;value).</tt></dd></dl>

<dl><dt><a name="AlreadyExistsError-__setstate__"><strong>__setstate__</strong></a>(...)</dt></dl>

<dl><dt><a name="AlreadyExistsError-with_traceback"><strong>with_traceback</strong></a>(...)</dt><dd><tt><a href="builtins.html#Exception">Exception</a>.<a href="#AlreadyExistsError-with_traceback">with_traceback</a>(tb)&nbsp;--<br>
set&nbsp;self.<strong>__traceback__</strong>&nbsp;to&nbsp;tb&nbsp;and&nbsp;return&nbsp;self.</tt></dd></dl>

<hr>
Data descriptors inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><strong>__cause__</strong></dt>
<dd><tt>exception&nbsp;cause</tt></dd>
</dl>
<dl><dt><strong>__context__</strong></dt>
<dd><tt>exception&nbsp;context</tt></dd>
</dl>
<dl><dt><strong>__dict__</strong></dt>
</dl>
<dl><dt><strong>__suppress_context__</strong></dt>
</dl>
<dl><dt><strong>__traceback__</strong></dt>
</dl>
<dl><dt><strong>args</strong></dt>
</dl>
</td></tr></table> <p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ffc8d8">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#000000" face="helvetica, arial"><a name="BadRequestError">class <strong>BadRequestError</strong></a>(<a href="webapi.html#WebAPIError">WebAPIError</a>)</font></td></tr>
    
<tr bgcolor="#ffc8d8"><td rowspan=2><tt>&nbsp;&nbsp;&nbsp;</tt></td>
<td colspan=2><tt><a href="#BadRequestError">BadRequestError</a>(url,&nbsp;response=None,&nbsp;message=None)<br>
&nbsp;<br>
<br>&nbsp;</tt></td></tr>
<tr><td>&nbsp;</td>
<td width="100%"><dl><dt>Method resolution order:</dt>
<dd><a href="webapi.html#BadRequestError">BadRequestError</a></dd>
<dd><a href="webapi.html#WebAPIError">WebAPIError</a></dd>
<dd><a href="webapi.html#MCError">MCError</a></dd>
<dd><a href="builtins.html#Exception">builtins.Exception</a></dd>
<dd><a href="builtins.html#BaseException">builtins.BaseException</a></dd>
<dd><a href="builtins.html#object">builtins.object</a></dd>
</dl>
<hr>
Data and other attributes defined here:<br>
<dl><dt><strong>Headline</strong> = 'Invalid request'</dl>

<hr>
Methods inherited from <a href="webapi.html#WebAPIError">WebAPIError</a>:<br>
<dl><dt><a name="BadRequestError-__init__"><strong>__init__</strong></a>(self, url, response=None, message=None)</dt><dd><tt>Initialize&nbsp;self.&nbsp;&nbsp;See&nbsp;help(type(self))&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<dl><dt><a name="BadRequestError-__str__"><strong>__str__</strong></a>(self)</dt><dd><tt>Return&nbsp;str(self).</tt></dd></dl>

<dl><dt><a name="BadRequestError-json"><strong>json</strong></a>(self)</dt></dl>

<hr>
Data descriptors inherited from <a href="webapi.html#MCError">MCError</a>:<br>
<dl><dt><strong>__weakref__</strong></dt>
<dd><tt>list&nbsp;of&nbsp;weak&nbsp;references&nbsp;to&nbsp;the&nbsp;object&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
<hr>
Static methods inherited from <a href="builtins.html#Exception">builtins.Exception</a>:<br>
<dl><dt><a name="BadRequestError-__new__"><strong>__new__</strong></a>(*args, **kwargs)<font color="#909090"><font face="helvetica, arial"> from <a href="builtins.html#type">builtins.type</a></font></font></dt><dd><tt>Create&nbsp;and&nbsp;return&nbsp;a&nbsp;new&nbsp;<a href="builtins.html#object">object</a>.&nbsp;&nbsp;See&nbsp;help(type)&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<hr>
Methods inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><a name="BadRequestError-__delattr__"><strong>__delattr__</strong></a>(self, name, /)</dt><dd><tt>Implement&nbsp;delattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="BadRequestError-__getattribute__"><strong>__getattribute__</strong></a>(self, name, /)</dt><dd><tt>Return&nbsp;getattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="BadRequestError-__reduce__"><strong>__reduce__</strong></a>(...)</dt><dd><tt>Helper&nbsp;for&nbsp;pickle.</tt></dd></dl>

<dl><dt><a name="BadRequestError-__repr__"><strong>__repr__</strong></a>(self, /)</dt><dd><tt>Return&nbsp;repr(self).</tt></dd></dl>

<dl><dt><a name="BadRequestError-__setattr__"><strong>__setattr__</strong></a>(self, name, value, /)</dt><dd><tt>Implement&nbsp;setattr(self,&nbsp;name,&nbsp;value).</tt></dd></dl>

<dl><dt><a name="BadRequestError-__setstate__"><strong>__setstate__</strong></a>(...)</dt></dl>

<dl><dt><a name="BadRequestError-with_traceback"><strong>with_traceback</strong></a>(...)</dt><dd><tt><a href="builtins.html#Exception">Exception</a>.<a href="#BadRequestError-with_traceback">with_traceback</a>(tb)&nbsp;--<br>
set&nbsp;self.<strong>__traceback__</strong>&nbsp;to&nbsp;tb&nbsp;and&nbsp;return&nbsp;self.</tt></dd></dl>

<hr>
Data descriptors inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><strong>__cause__</strong></dt>
<dd><tt>exception&nbsp;cause</tt></dd>
</dl>
<dl><dt><strong>__context__</strong></dt>
<dd><tt>exception&nbsp;context</tt></dd>
</dl>
<dl><dt><strong>__dict__</strong></dt>
</dl>
<dl><dt><strong>__suppress_context__</strong></dt>
</dl>
<dl><dt><strong>__traceback__</strong></dt>
</dl>
<dl><dt><strong>args</strong></dt>
</dl>
</td></tr></table> <p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ffc8d8">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#000000" face="helvetica, arial"><a name="HTTPClient">class <strong>HTTPClient</strong></a>(<a href="builtins.html#object">builtins.object</a>)</font></td></tr>
    
<tr bgcolor="#ffc8d8"><td rowspan=2><tt>&nbsp;&nbsp;&nbsp;</tt></td>
<td colspan=2><tt><a href="#HTTPClient">HTTPClient</a>(server_url,&nbsp;token,&nbsp;timeout=None)<br>
&nbsp;<br>
<br>&nbsp;</tt></td></tr>
<tr><td>&nbsp;</td>
<td width="100%">Methods defined here:<br>
<dl><dt><a name="HTTPClient-__init__"><strong>__init__</strong></a>(self, server_url, token, timeout=None)</dt><dd><tt>Initialize&nbsp;self.&nbsp;&nbsp;See&nbsp;help(type(self))&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<dl><dt><a name="HTTPClient-get_json"><strong>get_json</strong></a>(self, uri_suffix)</dt></dl>

<dl><dt><a name="HTTPClient-get_json_stream"><strong>get_json_stream</strong></a>(self, uri_suffix)</dt></dl>

<dl><dt><a name="HTTPClient-get_text"><strong>get_text</strong></a>(self, uri_suffix)</dt></dl>

<dl><dt><a name="HTTPClient-post_json"><strong>post_json</strong></a>(self, uri_suffix, data)</dt></dl>

<dl><dt><a name="HTTPClient-post_text"><strong>post_text</strong></a>(self, uri_suffix, data)</dt></dl>

<dl><dt><a name="HTTPClient-retry_request"><strong>retry_request</strong></a>(self, method, url, timeout=None, **args)</dt><dd><tt>Implements&nbsp;the&nbsp;functionality&nbsp;to&nbsp;retry&nbsp;on&nbsp;503&nbsp;response&nbsp;with&nbsp;random&nbsp;exponentially&nbsp;growing&nbsp;delay<br>
Use&nbsp;timemout&nbsp;=&nbsp;0&nbsp;to&nbsp;try&nbsp;the&nbsp;request&nbsp;exactly&nbsp;once<br>
Returns&nbsp;the&nbsp;response&nbsp;with&nbsp;status=503&nbsp;on&nbsp;timeout</tt></dd></dl>

<dl><dt><a name="HTTPClient-send_request"><strong>send_request</strong></a>(self, method, uri_suffix, headers=None, timeout=None, **args)</dt></dl>

<dl><dt><a name="HTTPClient-unpack_json"><strong>unpack_json</strong></a>(self, json_text)</dt></dl>

<dl><dt><a name="HTTPClient-unpack_json_data"><strong>unpack_json_data</strong></a>(self, response)</dt></dl>

<dl><dt><a name="HTTPClient-unpack_json_seq"><strong>unpack_json_seq</strong></a>(self, response)</dt></dl>

<hr>
Data descriptors defined here:<br>
<dl><dt><strong>__dict__</strong></dt>
<dd><tt>dictionary&nbsp;for&nbsp;instance&nbsp;variables&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
<dl><dt><strong>__weakref__</strong></dt>
<dd><tt>list&nbsp;of&nbsp;weak&nbsp;references&nbsp;to&nbsp;the&nbsp;object&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
<hr>
Data and other attributes defined here:<br>
<dl><dt><strong>DefaultTimeout</strong> = 1800.0</dl>

<dl><dt><strong>InitialRetry</strong> = 1.0</dl>

<dl><dt><strong>RS</strong> = b'\x1e'</dl>

<dl><dt><strong>RetryExponent</strong> = 1.5</dl>

</td></tr></table> <p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ffc8d8">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#000000" face="helvetica, arial"><a name="InvalidArgument">class <strong>InvalidArgument</strong></a>(<a href="webapi.html#WebAPIError">WebAPIError</a>)</font></td></tr>
    
<tr bgcolor="#ffc8d8"><td rowspan=2><tt>&nbsp;&nbsp;&nbsp;</tt></td>
<td colspan=2><tt><a href="#InvalidArgument">InvalidArgument</a>(url,&nbsp;response=None,&nbsp;message=None)<br>
&nbsp;<br>
<br>&nbsp;</tt></td></tr>
<tr><td>&nbsp;</td>
<td width="100%"><dl><dt>Method resolution order:</dt>
<dd><a href="webapi.html#InvalidArgument">InvalidArgument</a></dd>
<dd><a href="webapi.html#WebAPIError">WebAPIError</a></dd>
<dd><a href="webapi.html#MCError">MCError</a></dd>
<dd><a href="builtins.html#Exception">builtins.Exception</a></dd>
<dd><a href="builtins.html#BaseException">builtins.BaseException</a></dd>
<dd><a href="builtins.html#object">builtins.object</a></dd>
</dl>
<hr>
Data and other attributes defined here:<br>
<dl><dt><strong>Headline</strong> = 'Invalid argument'</dl>

<hr>
Methods inherited from <a href="webapi.html#WebAPIError">WebAPIError</a>:<br>
<dl><dt><a name="InvalidArgument-__init__"><strong>__init__</strong></a>(self, url, response=None, message=None)</dt><dd><tt>Initialize&nbsp;self.&nbsp;&nbsp;See&nbsp;help(type(self))&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<dl><dt><a name="InvalidArgument-__str__"><strong>__str__</strong></a>(self)</dt><dd><tt>Return&nbsp;str(self).</tt></dd></dl>

<dl><dt><a name="InvalidArgument-json"><strong>json</strong></a>(self)</dt></dl>

<hr>
Data descriptors inherited from <a href="webapi.html#MCError">MCError</a>:<br>
<dl><dt><strong>__weakref__</strong></dt>
<dd><tt>list&nbsp;of&nbsp;weak&nbsp;references&nbsp;to&nbsp;the&nbsp;object&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
<hr>
Static methods inherited from <a href="builtins.html#Exception">builtins.Exception</a>:<br>
<dl><dt><a name="InvalidArgument-__new__"><strong>__new__</strong></a>(*args, **kwargs)<font color="#909090"><font face="helvetica, arial"> from <a href="builtins.html#type">builtins.type</a></font></font></dt><dd><tt>Create&nbsp;and&nbsp;return&nbsp;a&nbsp;new&nbsp;<a href="builtins.html#object">object</a>.&nbsp;&nbsp;See&nbsp;help(type)&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<hr>
Methods inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><a name="InvalidArgument-__delattr__"><strong>__delattr__</strong></a>(self, name, /)</dt><dd><tt>Implement&nbsp;delattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="InvalidArgument-__getattribute__"><strong>__getattribute__</strong></a>(self, name, /)</dt><dd><tt>Return&nbsp;getattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="InvalidArgument-__reduce__"><strong>__reduce__</strong></a>(...)</dt><dd><tt>Helper&nbsp;for&nbsp;pickle.</tt></dd></dl>

<dl><dt><a name="InvalidArgument-__repr__"><strong>__repr__</strong></a>(self, /)</dt><dd><tt>Return&nbsp;repr(self).</tt></dd></dl>

<dl><dt><a name="InvalidArgument-__setattr__"><strong>__setattr__</strong></a>(self, name, value, /)</dt><dd><tt>Implement&nbsp;setattr(self,&nbsp;name,&nbsp;value).</tt></dd></dl>

<dl><dt><a name="InvalidArgument-__setstate__"><strong>__setstate__</strong></a>(...)</dt></dl>

<dl><dt><a name="InvalidArgument-with_traceback"><strong>with_traceback</strong></a>(...)</dt><dd><tt><a href="builtins.html#Exception">Exception</a>.<a href="#InvalidArgument-with_traceback">with_traceback</a>(tb)&nbsp;--<br>
set&nbsp;self.<strong>__traceback__</strong>&nbsp;to&nbsp;tb&nbsp;and&nbsp;return&nbsp;self.</tt></dd></dl>

<hr>
Data descriptors inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><strong>__cause__</strong></dt>
<dd><tt>exception&nbsp;cause</tt></dd>
</dl>
<dl><dt><strong>__context__</strong></dt>
<dd><tt>exception&nbsp;context</tt></dd>
</dl>
<dl><dt><strong>__dict__</strong></dt>
</dl>
<dl><dt><strong>__suppress_context__</strong></dt>
</dl>
<dl><dt><strong>__traceback__</strong></dt>
</dl>
<dl><dt><strong>args</strong></dt>
</dl>
</td></tr></table> <p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ffc8d8">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#000000" face="helvetica, arial"><a name="InvalidMetadataError">class <strong>InvalidMetadataError</strong></a>(<a href="webapi.html#WebAPIError">WebAPIError</a>)</font></td></tr>
    
<tr bgcolor="#ffc8d8"><td rowspan=2><tt>&nbsp;&nbsp;&nbsp;</tt></td>
<td colspan=2><tt><a href="#InvalidMetadataError">InvalidMetadataError</a>(url,&nbsp;response=None,&nbsp;message=None)<br>
&nbsp;<br>
<br>&nbsp;</tt></td></tr>
<tr><td>&nbsp;</td>
<td width="100%"><dl><dt>Method resolution order:</dt>
<dd><a href="webapi.html#InvalidMetadataError">InvalidMetadataError</a></dd>
<dd><a href="webapi.html#WebAPIError">WebAPIError</a></dd>
<dd><a href="webapi.html#MCError">MCError</a></dd>
<dd><a href="builtins.html#Exception">builtins.Exception</a></dd>
<dd><a href="builtins.html#BaseException">builtins.BaseException</a></dd>
<dd><a href="builtins.html#object">builtins.object</a></dd>
</dl>
<hr>
Methods defined here:<br>
<dl><dt><a name="InvalidMetadataError-__str__"><strong>__str__</strong></a>(self)</dt><dd><tt>Return&nbsp;str(self).</tt></dd></dl>

<hr>
Data and other attributes defined here:<br>
<dl><dt><strong>Headline</strong> = 'Invalid metadata'</dl>

<hr>
Methods inherited from <a href="webapi.html#WebAPIError">WebAPIError</a>:<br>
<dl><dt><a name="InvalidMetadataError-__init__"><strong>__init__</strong></a>(self, url, response=None, message=None)</dt><dd><tt>Initialize&nbsp;self.&nbsp;&nbsp;See&nbsp;help(type(self))&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<dl><dt><a name="InvalidMetadataError-json"><strong>json</strong></a>(self)</dt></dl>

<hr>
Data descriptors inherited from <a href="webapi.html#MCError">MCError</a>:<br>
<dl><dt><strong>__weakref__</strong></dt>
<dd><tt>list&nbsp;of&nbsp;weak&nbsp;references&nbsp;to&nbsp;the&nbsp;object&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
<hr>
Static methods inherited from <a href="builtins.html#Exception">builtins.Exception</a>:<br>
<dl><dt><a name="InvalidMetadataError-__new__"><strong>__new__</strong></a>(*args, **kwargs)<font color="#909090"><font face="helvetica, arial"> from <a href="builtins.html#type">builtins.type</a></font></font></dt><dd><tt>Create&nbsp;and&nbsp;return&nbsp;a&nbsp;new&nbsp;<a href="builtins.html#object">object</a>.&nbsp;&nbsp;See&nbsp;help(type)&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<hr>
Methods inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><a name="InvalidMetadataError-__delattr__"><strong>__delattr__</strong></a>(self, name, /)</dt><dd><tt>Implement&nbsp;delattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="InvalidMetadataError-__getattribute__"><strong>__getattribute__</strong></a>(self, name, /)</dt><dd><tt>Return&nbsp;getattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="InvalidMetadataError-__reduce__"><strong>__reduce__</strong></a>(...)</dt><dd><tt>Helper&nbsp;for&nbsp;pickle.</tt></dd></dl>

<dl><dt><a name="InvalidMetadataError-__repr__"><strong>__repr__</strong></a>(self, /)</dt><dd><tt>Return&nbsp;repr(self).</tt></dd></dl>

<dl><dt><a name="InvalidMetadataError-__setattr__"><strong>__setattr__</strong></a>(self, name, value, /)</dt><dd><tt>Implement&nbsp;setattr(self,&nbsp;name,&nbsp;value).</tt></dd></dl>

<dl><dt><a name="InvalidMetadataError-__setstate__"><strong>__setstate__</strong></a>(...)</dt></dl>

<dl><dt><a name="InvalidMetadataError-with_traceback"><strong>with_traceback</strong></a>(...)</dt><dd><tt><a href="builtins.html#Exception">Exception</a>.<a href="#InvalidMetadataError-with_traceback">with_traceback</a>(tb)&nbsp;--<br>
set&nbsp;self.<strong>__traceback__</strong>&nbsp;to&nbsp;tb&nbsp;and&nbsp;return&nbsp;self.</tt></dd></dl>

<hr>
Data descriptors inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><strong>__cause__</strong></dt>
<dd><tt>exception&nbsp;cause</tt></dd>
</dl>
<dl><dt><strong>__context__</strong></dt>
<dd><tt>exception&nbsp;context</tt></dd>
</dl>
<dl><dt><strong>__dict__</strong></dt>
</dl>
<dl><dt><strong>__suppress_context__</strong></dt>
</dl>
<dl><dt><strong>__traceback__</strong></dt>
</dl>
<dl><dt><strong>args</strong></dt>
</dl>
</td></tr></table> <p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ffc8d8">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#000000" face="helvetica, arial"><a name="MCError">class <strong>MCError</strong></a>(<a href="builtins.html#Exception">builtins.Exception</a>)</font></td></tr>
    
<tr><td bgcolor="#ffc8d8"><tt>&nbsp;&nbsp;&nbsp;</tt></td><td>&nbsp;</td>
<td width="100%"><dl><dt>Method resolution order:</dt>
<dd><a href="webapi.html#MCError">MCError</a></dd>
<dd><a href="builtins.html#Exception">builtins.Exception</a></dd>
<dd><a href="builtins.html#BaseException">builtins.BaseException</a></dd>
<dd><a href="builtins.html#object">builtins.object</a></dd>
</dl>
<hr>
Data descriptors defined here:<br>
<dl><dt><strong>__weakref__</strong></dt>
<dd><tt>list&nbsp;of&nbsp;weak&nbsp;references&nbsp;to&nbsp;the&nbsp;object&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
<hr>
Methods inherited from <a href="builtins.html#Exception">builtins.Exception</a>:<br>
<dl><dt><a name="MCError-__init__"><strong>__init__</strong></a>(self, /, *args, **kwargs)</dt><dd><tt>Initialize&nbsp;self.&nbsp;&nbsp;See&nbsp;help(type(self))&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<hr>
Static methods inherited from <a href="builtins.html#Exception">builtins.Exception</a>:<br>
<dl><dt><a name="MCError-__new__"><strong>__new__</strong></a>(*args, **kwargs)<font color="#909090"><font face="helvetica, arial"> from <a href="builtins.html#type">builtins.type</a></font></font></dt><dd><tt>Create&nbsp;and&nbsp;return&nbsp;a&nbsp;new&nbsp;<a href="builtins.html#object">object</a>.&nbsp;&nbsp;See&nbsp;help(type)&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<hr>
Methods inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><a name="MCError-__delattr__"><strong>__delattr__</strong></a>(self, name, /)</dt><dd><tt>Implement&nbsp;delattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="MCError-__getattribute__"><strong>__getattribute__</strong></a>(self, name, /)</dt><dd><tt>Return&nbsp;getattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="MCError-__reduce__"><strong>__reduce__</strong></a>(...)</dt><dd><tt>Helper&nbsp;for&nbsp;pickle.</tt></dd></dl>

<dl><dt><a name="MCError-__repr__"><strong>__repr__</strong></a>(self, /)</dt><dd><tt>Return&nbsp;repr(self).</tt></dd></dl>

<dl><dt><a name="MCError-__setattr__"><strong>__setattr__</strong></a>(self, name, value, /)</dt><dd><tt>Implement&nbsp;setattr(self,&nbsp;name,&nbsp;value).</tt></dd></dl>

<dl><dt><a name="MCError-__setstate__"><strong>__setstate__</strong></a>(...)</dt></dl>

<dl><dt><a name="MCError-__str__"><strong>__str__</strong></a>(self, /)</dt><dd><tt>Return&nbsp;str(self).</tt></dd></dl>

<dl><dt><a name="MCError-with_traceback"><strong>with_traceback</strong></a>(...)</dt><dd><tt><a href="builtins.html#Exception">Exception</a>.<a href="#MCError-with_traceback">with_traceback</a>(tb)&nbsp;--<br>
set&nbsp;self.<strong>__traceback__</strong>&nbsp;to&nbsp;tb&nbsp;and&nbsp;return&nbsp;self.</tt></dd></dl>

<hr>
Data descriptors inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><strong>__cause__</strong></dt>
<dd><tt>exception&nbsp;cause</tt></dd>
</dl>
<dl><dt><strong>__context__</strong></dt>
<dd><tt>exception&nbsp;context</tt></dd>
</dl>
<dl><dt><strong>__dict__</strong></dt>
</dl>
<dl><dt><strong>__suppress_context__</strong></dt>
</dl>
<dl><dt><strong>__traceback__</strong></dt>
</dl>
<dl><dt><strong>args</strong></dt>
</dl>
</td></tr></table> <p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ffc8d8">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#000000" face="helvetica, arial"><a name="MetaCatClient">class <strong>MetaCatClient</strong></a>(<a href="webapi.html#HTTPClient">HTTPClient</a>, <a href="metacat.common.auth_client.html#TokenAuthClientMixin">metacat.common.auth_client.TokenAuthClientMixin</a>)</font></td></tr>
    
<tr bgcolor="#ffc8d8"><td rowspan=2><tt>&nbsp;&nbsp;&nbsp;</tt></td>
<td colspan=2><tt><a href="#MetaCatClient">MetaCatClient</a>(server_url=None,&nbsp;auth_server_url=None,&nbsp;max_concurrent_queries=5,&nbsp;token=None,&nbsp;token_file=None,&nbsp;token_library=None,&nbsp;timeout=None)<br>
&nbsp;<br>
<br>&nbsp;</tt></td></tr>
<tr><td>&nbsp;</td>
<td width="100%"><dl><dt>Method resolution order:</dt>
<dd><a href="webapi.html#MetaCatClient">MetaCatClient</a></dd>
<dd><a href="webapi.html#HTTPClient">HTTPClient</a></dd>
<dd><a href="metacat.common.auth_client.html#TokenAuthClientMixin">metacat.common.auth_client.TokenAuthClientMixin</a></dd>
<dd><a href="builtins.html#object">builtins.object</a></dd>
</dl>
<hr>
Methods defined here:<br>
<dl><dt><a name="MetaCatClient-__init__"><strong>__init__</strong></a>(self, server_url=None, auth_server_url=None, max_concurrent_queries=5, token=None, token_file=None, token_library=None, timeout=None)</dt><dd><tt>Initializes&nbsp;the&nbsp;<a href="#MetaCatClient">MetaCatClient</a>&nbsp;<a href="builtins.html#object">object</a><br>
&nbsp;<br>
Arguments<br>
---------<br>
server_url&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;The&nbsp;server&nbsp;endpoint&nbsp;URL,&nbsp;defult&nbsp;=&nbsp;from&nbsp;METACAT_SERVER_URL&nbsp;environment&nbsp;variable&nbsp;<br>
auth_server_url&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;The&nbsp;endpoint&nbsp;URL&nbsp;for&nbsp;the&nbsp;Authentication&nbsp;server,&nbsp;default&nbsp;=&nbsp;server_url&nbsp;+&nbsp;"/auth"<br>
max_concurrent_queries&nbsp;:&nbsp;int,&nbsp;optional<br>
&nbsp;&nbsp;&nbsp;&nbsp;Controls&nbsp;the&nbsp;concurrency&nbsp;when&nbsp;asynchronous&nbsp;queries&nbsp;are&nbsp;used<br>
token_file&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;File&nbsp;path&nbsp;to&nbsp;read&nbsp;the&nbsp;authentication&nbsp;token&nbsp;from<br>
token&nbsp;:&nbsp;bytes&nbsp;or&nbsp;str&nbsp;or&nbsp;SignedToken<br>
&nbsp;&nbsp;&nbsp;&nbsp;Use&nbsp;this&nbsp;token&nbsp;for&nbsp;authentication,&nbsp;optional<br>
timeout&nbsp;:&nbsp;int&nbsp;or&nbsp;float<br>
&nbsp;&nbsp;&nbsp;&nbsp;Request&nbsp;timeout&nbsp;in&nbsp;seconds.&nbsp;Default:&nbsp;None&nbsp;-&nbsp;use&nbsp;default&nbsp;timeout,&nbsp;which&nbsp;is&nbsp;300&nbsp;seconds</tt></dd></dl>

<dl><dt><a name="MetaCatClient-add_child_dataset"><strong>add_child_dataset</strong></a>(self, parent_spec, child_spec)</dt><dd><tt>Adds&nbsp;a&nbsp;child&nbsp;dataset&nbsp;to&nbsp;a&nbsp;dataset.<br>
&nbsp;<br>
Arguments<br>
---------<br>
parent_spec&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Parent&nbsp;namespace,&nbsp;name&nbsp;("namespace:name")<br>
child_spec&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Child&nbsp;namespace,&nbsp;name&nbsp;("namespace:name")</tt></dd></dl>

<dl><dt><a name="MetaCatClient-add_files"><strong>add_files</strong></a>(self, dataset, file_list=None, namespace=None, query=None)</dt><dd><tt>Add&nbsp;existing&nbsp;files&nbsp;to&nbsp;an&nbsp;existing&nbsp;dataset.&nbsp;Requires&nbsp;client&nbsp;authentication.<br>
&nbsp;<br>
Arguments<br>
---------<br>
dataset&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;"namespace:name"&nbsp;or&nbsp;"name",&nbsp;if&nbsp;namespace&nbsp;argument&nbsp;is&nbsp;given<br>
query&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;MQL&nbsp;query&nbsp;to&nbsp;run&nbsp;and&nbsp;add&nbsp;files&nbsp;matching&nbsp;the&nbsp;query<br>
file_list&nbsp;:&nbsp;list<br>
&nbsp;&nbsp;&nbsp;&nbsp;List&nbsp;of&nbsp;dictionaries,&nbsp;one&nbsp;dictionary&nbsp;per&nbsp;file.&nbsp;Each&nbsp;dictionary&nbsp;must&nbsp;contain&nbsp;either&nbsp;a&nbsp;file&nbsp;id<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;..&nbsp;code-block::&nbsp;python<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;"fid":&nbsp;"abcd12345"&nbsp;}<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;or&nbsp;namespace/name:<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;..&nbsp;code-block::&nbsp;python<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;"name":&nbsp;"filename.data",&nbsp;"namespace":&nbsp;"my_namespace"&nbsp;}<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;or&nbsp;DID:<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;..&nbsp;code-block::&nbsp;python<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;"did":&nbsp;"my_namespace:filename.data"&nbsp;}<br>
&nbsp;<br>
namespace&nbsp;:&nbsp;str,&nbsp;optional<br>
&nbsp;&nbsp;&nbsp;&nbsp;Default&nbsp;namespace.&nbsp;If&nbsp;a&nbsp;``file_list``&nbsp;item&nbsp;is&nbsp;specified&nbsp;with&nbsp;a&nbsp;name&nbsp;without&nbsp;a&nbsp;namespace,&nbsp;the&nbsp;``default&nbsp;namespace``<br>
&nbsp;&nbsp;&nbsp;&nbsp;will&nbsp;be&nbsp;used.<br>
&nbsp;<br>
Returns<br>
-------<br>
int<br>
&nbsp;&nbsp;&nbsp;&nbsp;number&nbsp;of&nbsp;files&nbsp;added&nbsp;to&nbsp;the&nbsp;dataset<br>
&nbsp;<br>
Notes<br>
-----<br>
Either&nbsp;``file_list``&nbsp;or&nbsp;``query``&nbsp;must&nbsp;be&nbsp;specified,&nbsp;but&nbsp;not&nbsp;both</tt></dd></dl>

<dl><dt><a name="MetaCatClient-async_query"><strong>async_query</strong></a>(self, query, data=None, **args)</dt><dd><tt>Run&nbsp;the&nbsp;query&nbsp;asynchronously.&nbsp;Requires&nbsp;client&nbsp;authentication&nbsp;if&nbsp;save_as&nbsp;or&nbsp;add_to&nbsp;are&nbsp;used.<br>
&nbsp;<br>
Arguments<br>
---------<br>
query&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Query&nbsp;in&nbsp;MQL<br>
data&nbsp;:&nbsp;anything<br>
&nbsp;&nbsp;&nbsp;&nbsp;Arbitrary&nbsp;data&nbsp;associated&nbsp;with&nbsp;this&nbsp;query<br>
args&nbsp;:&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;Same&nbsp;keyword&nbsp;arguments&nbsp;as&nbsp;for&nbsp;the&nbsp;<a href="#MetaCatClient-query">query</a>()&nbsp;method<br>
&nbsp;<br>
Returns<br>
-------<br>
Promise<br>
&nbsp;&nbsp;&nbsp;&nbsp;``pythreader``&nbsp;Promise&nbsp;<a href="builtins.html#object">object</a>&nbsp;associated&nbsp;with&nbsp;this&nbsp;query.&nbsp;The&nbsp;promise&nbsp;<a href="builtins.html#object">object</a>&nbsp;will&nbsp;have&nbsp;Data&nbsp;attribute&nbsp;containig&nbsp;the&nbsp;<a href="builtins.html#object">object</a>&nbsp;passed&nbsp;as&nbsp;the&nbsp;``data``<br>
&nbsp;&nbsp;&nbsp;&nbsp;argument&nbsp;to&nbsp;the&nbsp;``async_query``&nbsp;call.&nbsp;<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;See&nbsp;notes&nbsp;below&nbsp;for&nbsp;more&nbsp;on&nbsp;how&nbsp;to&nbsp;use&nbsp;this&nbsp;method.</tt></dd></dl>

<dl><dt><a name="MetaCatClient-create_dataset"><strong>create_dataset</strong></a>(self, did, frozen=False, monotonic=False, metadata=None, metadata_requirements=None, files_query=None, subsets_query=None, description='')</dt><dd><tt>Creates&nbsp;new&nbsp;dataset.&nbsp;Requires&nbsp;client&nbsp;authentication.<br>
&nbsp;<br>
Arguments<br>
---------<br>
did&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;"namespace:name"<br>
frozen&nbsp;:&nbsp;bool<br>
monotonic&nbsp;:&nbsp;bool<br>
metadata&nbsp;:&nbsp;dict<br>
&nbsp;&nbsp;&nbsp;&nbsp;Dataset&nbsp;metadata<br>
metadata_requirements&nbsp;:&nbsp;dict<br>
&nbsp;&nbsp;&nbsp;&nbsp;Metadata&nbsp;requirements&nbsp;for&nbsp;files&nbsp;in&nbsp;the&nbsp;dataset<br>
file_query&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Run&nbsp;MQL&nbsp;file&nbsp;query&nbsp;and&nbsp;add&nbsp;resulting&nbsp;files&nbsp;to&nbsp;the&nbsp;new&nbsp;dataset<br>
dataset_query&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Run&nbsp;MQL&nbsp;dataset&nbsp;query&nbsp;and&nbsp;add&nbsp;resulting&nbsp;datasets&nbsp;to&nbsp;the&nbsp;new&nbsp;dataset&nbsp;as&nbsp;subsets<br>
description&nbsp;:&nbsp;str<br>
&nbsp;<br>
Returns<br>
-------<br>
dict<br>
&nbsp;&nbsp;&nbsp;&nbsp;created&nbsp;dataset&nbsp;attributes</tt></dd></dl>

<dl><dt><a name="MetaCatClient-create_named_query"><strong>create_named_query</strong></a>(self, namespace, name, source, parameters=[], update=False)</dt></dl>

<dl><dt><a name="MetaCatClient-create_namespace"><strong>create_namespace</strong></a>(self, name, owner_role=None, description=None)</dt><dd><tt>Creates&nbsp;new&nbsp;namespace.&nbsp;Requires&nbsp;client&nbsp;authentication.<br>
&nbsp;<br>
Arguments<br>
---------<br>
name&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Namespace&nbsp;name<br>
owner_role&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Owner&nbsp;role&nbsp;for&nbsp;the&nbsp;new&nbsp;namespace.&nbsp;The&nbsp;user&nbsp;must&nbsp;be&nbsp;a&nbsp;member&nbsp;of&nbsp;the&nbsp;role.<br>
&nbsp;&nbsp;&nbsp;&nbsp;Optional.&nbsp;If&nbsp;unspecified,&nbsp;the&nbsp;new&nbsp;namespace&nbsp;will&nbsp;be&nbsp;owned&nbsp;by&nbsp;the&nbsp;user.<br>
description&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;New&nbsp;namespace&nbsp;description<br>
&nbsp;<br>
Returns<br>
-------<br>
dict&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;New&nbsp;namespace&nbsp;information</tt></dd></dl>

<dl><dt><a name="MetaCatClient-declare_file"><strong>declare_file</strong></a>(self, did=None, namespace=None, name=None, auto_name=None, dataset_did=None, dataset_namespace=None, dataset_name=None, size=0, metadata={}, fid=None, parents=[], checksums={}, dry_run=False)</dt><dd><tt>Declare&nbsp;new&nbsp;file&nbsp;and&nbsp;add&nbsp;it&nbsp;to&nbsp;the&nbsp;dataset.&nbsp;Requires&nbsp;client&nbsp;authentication.<br>
&nbsp;<br>
Arguments<br>
---------<br>
did&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;"namespace:name"<br>
namespace&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;namespace<br>
name&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;name<br>
auto_name&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;pattern&nbsp;to&nbsp;use&nbsp;for&nbsp;file&nbsp;name&nbsp;auto&nbsp;generation,&nbsp;default&nbsp;None&nbsp;-&nbsp;do&nbsp;not&nbsp;auto-generate&nbsp;file&nbsp;name<br>
dataset_did&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;dataset&nbsp;"namespace:name"<br>
dataset_namespace&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;dataset&nbsp;namespace<br>
dataset_name&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;dataset&nbsp;name<br>
size&nbsp;:&nbsp;int<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;size&nbsp;in&nbsp;bytes,&nbsp;default&nbsp;0<br>
metadata&nbsp;:&nbsp;dict<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;metadata,&nbsp;default&nbsp;empty&nbsp;dictionary<br>
fid&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;id,&nbsp;default&nbsp;None&nbsp;-&nbsp;to&nbsp;be&nbsp;auto-generated<br>
checksums&nbsp;:&nbsp;dict<br>
&nbsp;&nbsp;&nbsp;&nbsp;dictionary&nbsp;with&nbsp;checksum&nbsp;values&nbsp;by&nbsp;the&nbsp;checksum&nbsp;type:&nbsp;{"type":"value",&nbsp;...}<br>
parents&nbsp;:&nbsp;list&nbsp;of&nbsp;dicts<br>
&nbsp;&nbsp;&nbsp;&nbsp;each&nbsp;dict&nbsp;represents&nbsp;one&nbsp;parent&nbsp;file.&nbsp;The&nbsp;dict&nbsp;must&nbsp;contain&nbsp;one&nbsp;of&nbsp;the&nbsp;the&nbsp;following<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;"fid"&nbsp;-&nbsp;parent&nbsp;file&nbsp;id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;"namespace"&nbsp;and&nbsp;"name"&nbsp;-&nbsp;parent&nbsp;file&nbsp;namespace&nbsp;and&nbsp;name<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;"did"&nbsp;-&nbsp;parent&nbsp;file&nbsp;DID&nbsp;("&lt;namespace&gt;:&lt;name&gt;")<br>
dry_run&nbsp;:&nbsp;boolean<br>
&nbsp;&nbsp;&nbsp;&nbsp;If&nbsp;true,&nbsp;run&nbsp;all&nbsp;the&nbsp;necessary&nbsp;checks&nbsp;but&nbsp;stop&nbsp;short&nbsp;of&nbsp;actual&nbsp;file&nbsp;declaraion&nbsp;or&nbsp;adding&nbsp;to&nbsp;a&nbsp;dataset.&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;If&nbsp;not&nbsp;all&nbsp;checks&nbsp;are&nbsp;successful,&nbsp;generate&nbsp;eirher&nbsp;<a href="#InvalidMetadataError">InvalidMetadataError</a>&nbsp;or&nbsp;WebApiError.<br>
&nbsp;&nbsp;&nbsp;&nbsp;Default:&nbsp;False&nbsp;=&nbsp;do&nbsp;declare<br>
&nbsp;<br>
Returns<br>
-------<br>
dict<br>
&nbsp;&nbsp;&nbsp;&nbsp;dictionary&nbsp;with&nbsp;file&nbsp;name,&nbsp;namespace&nbsp;and&nbsp;file&nbsp;id.&nbsp;Names&nbsp;and&nbsp;file&nbsp;ids&nbsp;will&nbsp;be&nbsp;auto-generated&nbsp;as&nbsp;necessary.<br>
&nbsp;<br>
Notes<br>
-----<br>
At&nbsp;least&nbsp;one&nbsp;of&nbsp;the&nbsp;following&nbsp;must&nbsp;be&nbsp;specified&nbsp;for&nbsp;the&nbsp;file:<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;did<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;namespace&nbsp;and&nbsp;either&nbsp;name&nbsp;or&nbsp;auto_name<br>
&nbsp;<br>
At&nbsp;least&nbsp;one&nbsp;of&nbsp;the&nbsp;following&nbsp;must&nbsp;be&nbsp;specified&nbsp;for&nbsp;the&nbsp;dataset:<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;dataset_did<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;dataset_namespace&nbsp;and&nbsp;dataset_name<br>
&nbsp;<br>
Auto-name&nbsp;pattern&nbsp;can&nbsp;be&nbsp;any&nbsp;string&nbsp;with&nbsp;the&nbsp;following&nbsp;substrings,&nbsp;which&nbsp;will&nbsp;be&nbsp;replaced&nbsp;with&nbsp;appropriate&nbsp;values&nbsp;to&nbsp;generate&nbsp;the&nbsp;file&nbsp;name:<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;$clock&nbsp;-&nbsp;current&nbsp;interger&nbsp;timestamp&nbsp;in&nbsp;milliseconds<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;$clock3&nbsp;-&nbsp;last&nbsp;3&nbsp;digits&nbsp;of&nbsp;$clock&nbsp;-&nbsp;milliseconds&nbsp;only<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;$clock6&nbsp;-&nbsp;last&nbsp;6&nbsp;digits&nbsp;of&nbsp;$clock<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;$clock9&nbsp;-&nbsp;last&nbsp;9&nbsp;digits&nbsp;of&nbsp;$clock<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;$uuid&nbsp;-&nbsp;random&nbsp;UUID&nbsp;in&nbsp;hexadecimal&nbsp;representation,&nbsp;32&nbsp;hex&nbsp;digits<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;$uuid16&nbsp;-&nbsp;16&nbsp;hex&nbsp;digits&nbsp;from&nbsp;random&nbsp;UUID&nbsp;hexadecimal&nbsp;representation<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;$uuid8&nbsp;-&nbsp;8&nbsp;hex&nbsp;digits&nbsp;from&nbsp;random&nbsp;UUID&nbsp;hexadecimal&nbsp;representation<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;$fid&nbsp;-&nbsp;file&nbsp;id</tt></dd></dl>

<dl><dt><a name="MetaCatClient-declare_files"><strong>declare_files</strong></a>(self, dataset, files, namespace=None, dry_run=False, as_required=None)</dt><dd><tt>Declare&nbsp;new&nbsp;files&nbsp;and&nbsp;add&nbsp;them&nbsp;to&nbsp;an&nbsp;existing&nbsp;dataset.&nbsp;Requires&nbsp;client&nbsp;authentication.<br>
&nbsp;<br>
Arguments<br>
---------<br>
dataset&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;"namespace:name"<br>
files&nbsp;:&nbsp;list&nbsp;or&nbsp;dict<br>
&nbsp;&nbsp;&nbsp;&nbsp;List&nbsp;of&nbsp;dictionaries,&nbsp;one&nbsp;dictionary&nbsp;per&nbsp;a&nbsp;file&nbsp;to&nbsp;be&nbsp;declared.&nbsp;See&nbsp;Notes&nbsp;below&nbsp;for&nbsp;the&nbsp;expected&nbsp;contents&nbsp;of&nbsp;each<br>
&nbsp;&nbsp;&nbsp;&nbsp;dictionary.<br>
&nbsp;&nbsp;&nbsp;&nbsp;For&nbsp;convenience,&nbsp;if&nbsp;declaring&nbsp;single&nbsp;file,&nbsp;the&nbsp;argument&nbsp;can&nbsp;be&nbsp;the&nbsp;single&nbsp;file&nbsp;dictionary&nbsp;instead&nbsp;of&nbsp;a&nbsp;list.<br>
namespace:&nbsp;str,&nbsp;optional<br>
&nbsp;&nbsp;&nbsp;&nbsp;Default&nbsp;namespace&nbsp;for&nbsp;files&nbsp;to&nbsp;be&nbsp;declared<br>
dry_run&nbsp;:&nbsp;boolean<br>
&nbsp;&nbsp;&nbsp;&nbsp;If&nbsp;true,&nbsp;run&nbsp;all&nbsp;the&nbsp;necessary&nbsp;checks&nbsp;but&nbsp;stop&nbsp;short&nbsp;of&nbsp;actual&nbsp;file&nbsp;declaraion&nbsp;or&nbsp;adding&nbsp;to&nbsp;a&nbsp;dataset.&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;If&nbsp;not&nbsp;all&nbsp;checks&nbsp;are&nbsp;successful,&nbsp;generate&nbsp;eirher&nbsp;<a href="#InvalidMetadataError">InvalidMetadataError</a>&nbsp;or&nbsp;WebApiError.<br>
&nbsp;&nbsp;&nbsp;&nbsp;Default:&nbsp;False&nbsp;=&nbsp;do&nbsp;declare<br>
&nbsp;<br>
Returns<br>
-------<br>
list<br>
&nbsp;&nbsp;&nbsp;&nbsp;list&nbsp;of&nbsp;dictionaries,&nbsp;one&nbsp;dictionary&nbsp;per&nbsp;file&nbsp;with&nbsp;file&nbsp;ids:&nbsp;{&nbsp;"fid":&nbsp;"..."&nbsp;}<br>
&nbsp;<br>
Notes<br>
-----<br>
Each&nbsp;file&nbsp;to&nbsp;be&nbsp;declared&nbsp;must&nbsp;be&nbsp;represented&nbsp;with&nbsp;a&nbsp;dictionary.&nbsp;The&nbsp;dictionary&nbsp;must&nbsp;contain&nbsp;one&nbsp;of:<br>
&nbsp;<br>
"did"&nbsp;-&nbsp;string&nbsp;in&nbsp;the&nbsp;format&nbsp;"&lt;namespace&gt;:&lt;name&gt;"<br>
&nbsp;<br>
"name"&nbsp;-&nbsp;file&nbsp;name&nbsp;and&nbsp;optionaly&nbsp;"namespace".&nbsp;If&nbsp;namespace&nbsp;is&nbsp;not&nbsp;present,&nbsp;the&nbsp;``namespace``&nbsp;argument&nbsp;will&nbsp;be&nbsp;used<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;as&nbsp;the&nbsp;default&nbsp;namespace<br>
&nbsp;<br>
"auto_name"&nbsp;-&nbsp;pattern&nbsp;to&nbsp;auto-generate&nbsp;file&nbsp;name<br>
&nbsp;<br>
..&nbsp;code-block::&nbsp;python<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"namespace":&nbsp;"namespace",&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;optional,&nbsp;namespace&nbsp;can&nbsp;be&nbsp;specified&nbsp;for&nbsp;each&nbsp;file&nbsp;explicitly&nbsp;or&nbsp;implicitly&nbsp;using&nbsp;the&nbsp;namespace=...&nbsp;argument<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"name":&nbsp;"filename",&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;optional,<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"did":&nbsp;"namespace:filename",&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;optional,&nbsp;convenience&nbsp;for&nbsp;Rucio&nbsp;users<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;either&nbsp;"did"&nbsp;or&nbsp;"name",&nbsp;"namespace"&nbsp;must&nbsp;be&nbsp;present<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"size":&nbsp;...,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;required,&nbsp;integer&nbsp;number&nbsp;of&nbsp;bytes<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"metadata":&nbsp;{...},&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;optional,&nbsp;file&nbsp;metadata,&nbsp;a&nbsp;dictionary&nbsp;with&nbsp;arbitrary&nbsp;JSON'able&nbsp;contents<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"fid":&nbsp;&nbsp;"...",&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;optional,&nbsp;file&nbsp;id.&nbsp;Will&nbsp;be&nbsp;auto-generated&nbsp;if&nbsp;unspecified.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;if&nbsp;specified,&nbsp;must&nbsp;be&nbsp;unique<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"parents":&nbsp;[...],&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;optional,&nbsp;list&nbsp;of&nbsp;dicts,&nbsp;one&nbsp;dict&nbsp;per&nbsp;parent.&nbsp;See&nbsp;below.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"checksums":&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;optional,&nbsp;checksums&nbsp;dictionary<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"method":&nbsp;"value",...<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"auto_name":&nbsp;"..."&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;optional,&nbsp;pattern&nbsp;to&nbsp;auto-generate&nbsp;file&nbsp;name&nbsp;if&nbsp;name&nbsp;is&nbsp;not&nbsp;specified&nbsp;or&nbsp;null<br>
&nbsp;&nbsp;&nbsp;&nbsp;},...<br>
&nbsp;<br>
Parents&nbsp;are&nbsp;specified&nbsp;with&nbsp;dictionaries,&nbsp;one&nbsp;dictionary&nbsp;per&nbsp;file.&nbsp;Each&nbsp;dictionary&nbsp;specifies&nbsp;the&nbsp;parent&nbsp;file&nbsp;in&nbsp;one&nbsp;of&nbsp;three&nbsp;ways:<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;"did":&nbsp;"&lt;namespace&gt;:&lt;name&gt;"<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;"namespace":"...",&nbsp;"name":"..."<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;"fid":&nbsp;"&lt;file&nbsp;id&gt;"<br>
&nbsp;<br>
DEPRECATED:&nbsp;if&nbsp;the&nbsp;parent&nbsp;is&nbsp;specified&nbsp;with&nbsp;a&nbsp;string&nbsp;instead&nbsp;of&nbsp;a&nbsp;dictionary,&nbsp;it&nbsp;is&nbsp;interpreferd&nbsp;as&nbsp;the&nbsp;parent&nbsp;file&nbsp;id.</tt></dd></dl>

<dl><dt><a name="MetaCatClient-delete_file"><strong>delete_file</strong></a>(self, did=None, namespace=None, name=None, fid=None)</dt><dd><tt>Delete&nbsp;an&nbsp;existing&nbsp;file.&nbsp;The&nbsp;file&nbsp;will&nbsp;be&nbsp;removed&nbsp;from&nbsp;all&nbsp;datasets&nbsp;and&nbsp;the&nbsp;database&nbsp;and&nbsp;its&nbsp;name&nbsp;and&nbsp;file&nbsp;id&nbsp;can&nbsp;be&nbsp;reused.<br>
&nbsp;<br>
Arguments<br>
---------<br>
did&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;"namespace:name"<br>
fid&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;id<br>
namespace&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;namespace<br>
name&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;name<br>
retire&nbsp;:&nbsp;bool<br>
&nbsp;&nbsp;&nbsp;&nbsp;whether&nbsp;the&nbsp;file&nbsp;should&nbsp;be&nbsp;retired</tt></dd></dl>

<dl><dt><a name="MetaCatClient-get_category"><strong>get_category</strong></a>(self, path)</dt><dd><tt>Get&nbsp;category&nbsp;information<br>
&nbsp;<br>
Returns<br>
-------<br>
dict&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;A&nbsp;dictionary&nbsp;with&nbsp;category&nbsp;information&nbsp;or&nbsp;None&nbsp;if&nbsp;not&nbsp;found</tt></dd></dl>

<dl><dt><a name="MetaCatClient-get_dataset"><strong>get_dataset</strong></a>(self, did=None, namespace=None, name=None, exact_file_count=False)</dt><dd><tt>Gets&nbsp;single&nbsp;dataset<br>
&nbsp;<br>
Arguments<br>
---------<br>
did&nbsp;:&nbsp;str&nbsp;-&nbsp;"namespace:name"<br>
namespace&nbsp;:&nbsp;str<br>
name&nbsp;:&nbsp;str<br>
&nbsp;<br>
Returns<br>
-------<br>
dict<br>
&nbsp;&nbsp;&nbsp;&nbsp;dataset&nbsp;attributes&nbsp;or&nbsp;None&nbsp;if&nbsp;the&nbsp;dataset&nbsp;was&nbsp;not&nbsp;found</tt></dd></dl>

<dl><dt><a name="MetaCatClient-get_dataset_counts"><strong>get_dataset_counts</strong></a>(self, did=None, namespace=None, name=None)</dt><dd><tt>Gets&nbsp;single&nbsp;dataset&nbsp;files,&nbsp;subsets,&nbsp;supersets,&nbsp;etc.&nbsp;counts<br>
&nbsp;<br>
Arguments<br>
---------<br>
did&nbsp;:&nbsp;str&nbsp;-&nbsp;"namespace:name"<br>
namespace&nbsp;:&nbsp;str<br>
name&nbsp;:&nbsp;str<br>
&nbsp;<br>
Returns<br>
-------<br>
dict<br>
&nbsp;&nbsp;&nbsp;&nbsp;dataset&nbsp;counts&nbsp;or&nbsp;None&nbsp;if&nbsp;the&nbsp;dataset&nbsp;was&nbsp;not&nbsp;found</tt></dd></dl>

<dl><dt><a name="MetaCatClient-get_dataset_files"><strong>get_dataset_files</strong></a>(self, did, namespace=None, name=None, with_metadata=False, include_retired_files=False)</dt><dd><tt>Gets&nbsp;single&nbsp;dataset<br>
&nbsp;<br>
Arguments<br>
---------<br>
did&nbsp;:&nbsp;str&nbsp;-&nbsp;"namespace:name"<br>
namespace&nbsp;:&nbsp;str<br>
name&nbsp;:&nbsp;str<br>
&nbsp;<br>
Returns<br>
-------<br>
generator<br>
&nbsp;&nbsp;&nbsp;&nbsp;generates&nbsp;sequence&nbsp;of&nbsp;dictionaries,&nbsp;one&nbsp;dictionary&nbsp;per&nbsp;file</tt></dd></dl>

<dl><dt><a name="MetaCatClient-get_file"><strong>get_file</strong></a>(self, name=None, namespace=None, fid=None, did=None, with_metadata=True, with_provenance=True, with_datasets=False)</dt><dd><tt>Get&nbsp;one&nbsp;file&nbsp;record<br>
&nbsp;<br>
Arguments<br>
---------<br>
fid&nbsp;:&nbsp;str,&nbsp;optional<br>
&nbsp;&nbsp;&nbsp;&nbsp;File&nbsp;id<br>
name&nbsp;:&nbsp;str,&nbsp;optional<br>
namespace&nbsp;:&nbsp;str,&nbsp;optional<br>
&nbsp;&nbsp;&nbsp;&nbsp;name&nbsp;and&nbsp;namespace&nbsp;must&nbsp;be&nbsp;specified&nbsp;together<br>
did&nbsp;:&nbsp;str,&nbsp;optional<br>
&nbsp;&nbsp;&nbsp;&nbsp;"nemaspace:name"<br>
with_metadata&nbsp;:&nbsp;boolean<br>
&nbsp;&nbsp;&nbsp;&nbsp;whether&nbsp;to&nbsp;include&nbsp;file&nbsp;metadata<br>
with_provenance&nbsp;:&nbsp;boolean<br>
&nbsp;&nbsp;&nbsp;&nbsp;whether&nbsp;to&nbsp;include&nbsp;parents&nbsp;and&nbsp;children&nbsp;list<br>
with_datasets&nbsp;:&nbsp;boolean<br>
&nbsp;&nbsp;&nbsp;&nbsp;whether&nbsp;to&nbsp;include&nbsp;the&nbsp;list&nbsp;of&nbsp;datasets&nbsp;the&nbsp;file&nbsp;is&nbsp;in<br>
&nbsp;<br>
Returns<br>
-------<br>
dict<br>
&nbsp;&nbsp;&nbsp;&nbsp;dictionary&nbsp;with&nbsp;file&nbsp;information&nbsp;or&nbsp;None&nbsp;if&nbsp;the&nbsp;file&nbsp;was&nbsp;not&nbsp;found<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;..&nbsp;code-block::&nbsp;python<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"name":&nbsp;"namespace:filename",&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;file&nbsp;name,&nbsp;namespace<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"fid":&nbsp;&nbsp;"...",&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;files&nbsp;id<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"creator":&nbsp;&nbsp;"...",&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;username&nbsp;of&nbsp;the&nbsp;file&nbsp;creator<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"created_timestamp":&nbsp;&nbsp;&nbsp;...,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;numeric&nbsp;UNIX&nbsp;timestamp<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"size":&nbsp;...,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;file&nbsp;size&nbsp;in&nbsp;bytes<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"checksums":&nbsp;{&nbsp;...&nbsp;},&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;file&nbsp;checksums<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;included&nbsp;if&nbsp;with_provenance=True<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"parents":&nbsp;&nbsp;["fid",...],&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;list&nbsp;of&nbsp;ids&nbsp;for&nbsp;the&nbsp;file&nbsp;parent&nbsp;files<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"children":&nbsp;["fid",...],&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;list&nbsp;of&nbsp;ids&nbsp;for&nbsp;the&nbsp;file&nbsp;child&nbsp;files<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;included&nbsp;if&nbsp;with_metadata=True<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"metadata":&nbsp;{&nbsp;...&nbsp;},&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;file&nbsp;metadata<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;included&nbsp;if&nbsp;with_datasets=True<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"datasets":&nbsp;[<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{"namespace":"...",&nbsp;"name":"..."},&nbsp;...<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;]<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;<br>
Notes<br>
-----<br>
Retrieving&nbsp;file&nbsp;provenance&nbsp;and&nbsp;metadata&nbsp;takes&nbsp;slightly&nbsp;longer&nbsp;time</tt></dd></dl>

<dl><dt><a name="MetaCatClient-get_files"><strong>get_files</strong></a>(self, lookup_list, with_metadata=True, with_provenance=True)</dt><dd><tt>Get&nbsp;many&nbsp;file&nbsp;records<br>
&nbsp;<br>
Arguments<br>
---------<br>
lookup_list&nbsp;:&nbsp;list<br>
&nbsp;&nbsp;&nbsp;&nbsp;List&nbsp;of&nbsp;dictionaries,&nbsp;one&nbsp;dictionary&nbsp;per&nbsp;file.&nbsp;Each&nbsp;dictionary&nbsp;must&nbsp;have&nbsp;either<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"did":"namespace:name",&nbsp;or<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"namespace":"..."&nbsp;and&nbsp;"name":"..."&nbsp;or<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"fid":"file&nbsp;id"<br>
with_metadata&nbsp;:&nbsp;boolean<br>
&nbsp;&nbsp;&nbsp;&nbsp;whether&nbsp;to&nbsp;include&nbsp;file&nbsp;metadata<br>
with_provenance:<br>
&nbsp;&nbsp;&nbsp;&nbsp;whether&nbsp;to&nbsp;include&nbsp;parents&nbsp;and&nbsp;children&nbsp;list<br>
&nbsp;<br>
Returns<br>
-------<br>
List&nbsp;of&nbsp;file&nbsp;records,&nbsp;each&nbsp;record&nbsp;is&nbsp;the&nbsp;same&nbsp;as&nbsp;returned&nbsp;by&nbsp;<a href="#MetaCatClient-get_file">get_file</a>()</tt></dd></dl>

<dl><dt><a name="MetaCatClient-get_named_query"><strong>get_named_query</strong></a>(self, namespace, name)</dt><dd><tt>Get&nbsp;named&nbsp;query<br>
&nbsp;<br>
Arguments<br>
---------<br>
namespace&nbsp;:&nbsp;str<br>
name&nbsp;:&nbsp;str<br>
&nbsp;<br>
Returns<br>
-------<br>
dict&nbsp;or&nbsp;None<br>
&nbsp;&nbsp;&nbsp;&nbsp;A&nbsp;dictionary&nbsp;with&nbsp;information&nbsp;about&nbsp;the&nbsp;named&nbsp;query&nbsp;or&nbsp;None&nbsp;if&nbsp;the&nbsp;named&nbsp;query&nbsp;does&nbsp;not&nbsp;exist.</tt></dd></dl>

<dl><dt><a name="MetaCatClient-get_namespace"><strong>get_namespace</strong></a>(self, name)</dt><dd><tt>Get&nbsp;information&nbsp;about&nbsp;a&nbsp;snamespace<br>
&nbsp;<br>
Arguments<br>
---------<br>
name&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Namespace&nbsp;name<br>
&nbsp;<br>
Returns<br>
-------<br>
dict&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;Namespace&nbsp;information&nbsp;or&nbsp;None&nbsp;if&nbsp;the&nbsp;namespace&nbsp;was&nbsp;not&nbsp;found</tt></dd></dl>

<dl><dt><a name="MetaCatClient-get_namespaces"><strong>get_namespaces</strong></a>(self, names)</dt><dd><tt>Get&nbsp;information&nbsp;for&nbsp;multiple&nbsp;namespaces<br>
&nbsp;<br>
Arguments<br>
---------<br>
names&nbsp;:&nbsp;list&nbsp;of&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Namespace&nbsp;names<br>
&nbsp;<br>
Returns<br>
-------<br>
list&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;Namespace&nbsp;information</tt></dd></dl>

<dl><dt><a name="MetaCatClient-get_version"><strong>get_version</strong></a>(self)</dt><dd><tt>Returns&nbsp;server&nbsp;version&nbsp;as&nbsp;text</tt></dd></dl>

<dl><dt><a name="MetaCatClient-list_categories"><strong>list_categories</strong></a>(self, root=None)</dt><dd><tt>List&nbsp;namespaces<br>
&nbsp;<br>
Arguments<br>
---------<br>
root&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Optional,&nbsp;if&nbsp;present,&nbsp;list&nbsp;only&nbsp;categories&nbsp;under&nbsp;the&nbsp;root<br>
&nbsp;<br>
Returns<br>
-------<br>
list&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;List&nbsp;of&nbsp;dictionaries&nbsp;with&nbsp;category&nbsp;information&nbsp;sorted&nbsp;by&nbsp;category&nbsp;path</tt></dd></dl>

<dl><dt><a name="MetaCatClient-list_datasets"><strong>list_datasets</strong></a>(self, namespace_pattern=None, name_pattern=None, with_counts=False)</dt><dd><tt>Gets&nbsp;the&nbsp;list&nbsp;of&nbsp;datasets&nbsp;with&nbsp;namespace/name&nbsp;matching&nbsp;the&nbsp;templates.&nbsp;The&nbsp;templates&nbsp;are<br>
Python&nbsp;``fnmatch``&nbsp;module&nbsp;style&nbsp;templates&nbsp;where&nbsp;``'*'``&nbsp;matches&nbsp;any&nbsp;substring&nbsp;and&nbsp;``'?'``&nbsp;matches&nbsp;a&nbsp;single&nbsp;character.<br>
&nbsp;<br>
Arguments<br>
---------<br>
namespace_pattern&nbsp;:&nbsp;str<br>
name_pattern&nbsp;:&nbsp;str<br>
with_file_counts&nbsp;:&nbsp;boolean<br>
&nbsp;&nbsp;&nbsp;&nbsp;controls&nbsp;whether&nbsp;the&nbsp;results&nbsp;should&nbsp;include&nbsp;file&nbsp;counts&nbsp;or&nbsp;dataset&nbsp;names&nbsp;only<br>
&nbsp;<br>
Yields<br>
------<br>
generator<br>
&nbsp;&nbsp;&nbsp;&nbsp;yields&nbsp;dictionaries&nbsp;like&nbsp;{"namespace":...,&nbsp;"name":...,&nbsp;"file_count":...}</tt></dd></dl>

<dl><dt><a name="MetaCatClient-list_named_queries"><strong>list_named_queries</strong></a>(self, namespace=None)</dt><dd><tt>Get&nbsp;multiple&nbsp;named&nbsp;queries<br>
&nbsp;<br>
Arguments<br>
---------<br>
namespace&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;optional,&nbsp;if&nbsp;specified&nbsp;the&nbsp;list&nbsp;will&nbsp;include&nbsp;all&nbsp;named&nbsp;queries&nbsp;in&nbsp;the&nbsp;namespace.&nbsp;Orherwise&nbsp;all&nbsp;named&nbsp;queries&nbsp;will&nbsp;be&nbsp;returned<br>
&nbsp;<br>
Returns<br>
-------<br>
list<br>
&nbsp;&nbsp;&nbsp;&nbsp;List&nbsp;of&nbsp;dictionaries&nbsp;with&nbsp;information&nbsp;about&nbsp;the&nbsp;named&nbsp;queries.</tt></dd></dl>

<dl><dt><a name="MetaCatClient-list_namespaces"><strong>list_namespaces</strong></a>(self, pattern=None, owner_user=None, owner_role=None, directly=False)</dt><dd><tt>List&nbsp;namespaces<br>
&nbsp;<br>
Arguments<br>
---------<br>
pattern&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Optional&nbsp;fnmatch&nbsp;style&nbsp;pattern&nbsp;to&nbsp;filter&nbsp;namespaces&nbsp;by&nbsp;name<br>
owner_user&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Optional,&nbsp;return&nbsp;only&nbsp;namespaces&nbsp;owned&nbsp;by&nbsp;the&nbsp;specified&nbsp;user<br>
directly&nbsp;:&nbsp;boolean<br>
&nbsp;&nbsp;&nbsp;&nbsp;If&nbsp;False&nbsp;and&nbsp;owner_user&nbsp;is&nbsp;specified,&nbsp;return&nbsp;also&nbsp;namespaces&nbsp;owned&nbsp;by&nbsp;all&nbsp;roles&nbsp;the&nbsp;user&nbsp;is&nbsp;in<br>
&nbsp;&nbsp;&nbsp;&nbsp;Ignored&nbsp;if&nbsp;owner_user&nbsp;is&nbsp;not&nbsp;specified<br>
owner_role&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Optional,&nbsp;return&nbsp;only&nbsp;namespaces&nbsp;owned&nbsp;by&nbsp;the&nbsp;specified&nbsp;role.<br>
&nbsp;&nbsp;&nbsp;&nbsp;Ignored&nbsp;if&nbsp;owner_user&nbsp;is&nbsp;also&nbsp;specified<br>
&nbsp;<br>
Returns<br>
-------<br>
list&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;List&nbsp;of&nbsp;dictionaries&nbsp;with&nbsp;namespace&nbsp;information&nbsp;sorted&nbsp;by&nbsp;the&nbsp;namespace&nbsp;name</tt></dd></dl>

<dl><dt><a name="MetaCatClient-move_files"><strong>move_files</strong></a>(self, namespace, file_list=None, query=None)</dt><dd><tt>Arguments<br>
---------<br>
namespace&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;namespace&nbsp;to&nbsp;move&nbsp;files&nbsp;to<br>
query&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;MQL&nbsp;query&nbsp;to&nbsp;run&nbsp;and&nbsp;add&nbsp;files&nbsp;matching&nbsp;the&nbsp;query<br>
file_list&nbsp;:&nbsp;list<br>
&nbsp;&nbsp;&nbsp;&nbsp;List&nbsp;of&nbsp;dictionaries,&nbsp;one&nbsp;dictionary&nbsp;per&nbsp;file.&nbsp;Each&nbsp;dictionary&nbsp;must&nbsp;contain&nbsp;either&nbsp;a&nbsp;file&nbsp;id<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;..&nbsp;code-block::&nbsp;python<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;"fid":&nbsp;"abcd12345"&nbsp;}<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;or&nbsp;namespace/name:<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;..&nbsp;code-block::&nbsp;python<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;"name":&nbsp;"filename.data",&nbsp;"namespace":&nbsp;"my_namespace"&nbsp;}<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;or&nbsp;DID:<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;..&nbsp;code-block::&nbsp;python<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;"did":&nbsp;"my_namespace:filename.data"&nbsp;}<br>
Returns<br>
-------<br>
tuple<br>
&nbsp;&nbsp;&nbsp;&nbsp;number&nbsp;of&nbsp;files&nbsp;moved,&nbsp;list&nbsp;of&nbsp;errors,&nbsp;if&nbsp;any</tt></dd></dl>

<dl><dt><a name="MetaCatClient-query"><strong>query</strong></a>(self, query, namespace=None, with_metadata=False, with_provenance=False, save_as=None, add_to=None, include_retired_files=False, summary=None, batch_size=0)</dt><dd><tt>Run&nbsp;file&nbsp;query.&nbsp;Requires&nbsp;client&nbsp;authentication&nbsp;if&nbsp;save_as&nbsp;or&nbsp;add_to&nbsp;are&nbsp;used.<br>
&nbsp;<br>
Arguments<br>
---------<br>
query&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Query&nbsp;in&nbsp;MQL<br>
namespace&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;default&nbsp;namespace&nbsp;for&nbsp;the&nbsp;query<br>
include_retired_files:<br>
&nbsp;&nbsp;&nbsp;&nbsp;boolean,&nbsp;whether&nbsp;to&nbsp;include&nbsp;retired&nbsp;files&nbsp;into&nbsp;the&nbsp;query&nbsp;results,&nbsp;default=False<br>
with_metadata&nbsp;:&nbsp;boolean<br>
&nbsp;&nbsp;&nbsp;&nbsp;whether&nbsp;to&nbsp;return&nbsp;file&nbsp;metadata<br>
with_provenance&nbsp;:&nbsp;boolean<br>
&nbsp;&nbsp;&nbsp;&nbsp;whether&nbsp;to&nbsp;return&nbsp;parents&nbsp;and&nbsp;children&nbsp;list<br>
save_as&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;namespace:name&nbsp;for&nbsp;a&nbsp;new&nbsp;dataset&nbsp;to&nbsp;create&nbsp;and&nbsp;add&nbsp;found&nbsp;files&nbsp;to<br>
add_to&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;namespace:name&nbsp;for&nbsp;an&nbsp;existing&nbsp;dataset&nbsp;to&nbsp;add&nbsp;found&nbsp;files&nbsp;to<br>
summary&nbsp;:&nbsp;str&nbsp;or&nbsp;None<br>
&nbsp;&nbsp;&nbsp;&nbsp;"count"&nbsp;-&nbsp;return a list with dict [{"count": nfiles, "total_size", nbytes}]<br>
&nbsp;&nbsp;&nbsp;&nbsp;"keys"&nbsp;-&nbsp;return&nbsp;list of list &nbsp;of&nbsp;all&nbsp;top&nbsp;level&nbsp;metadata&nbsp;keys&nbsp;for&nbsp;the&nbsp;selected&nbsp;files<br>
&nbsp;&nbsp;&nbsp;&nbsp;``summary``&nbsp;can&nbsp;not&nbsp;be&nbsp;used&nbsp;together&nbsp;with&nbsp;``save_as``&nbsp;or&nbsp;``add_to``<br>
&nbsp;<br>
Returns<br>
-------<br>
list&nbsp;of&nbsp;dicts<br>
&nbsp;&nbsp;&nbsp;&nbsp;dictionary&nbsp;with&nbsp;file&nbsp;information.&nbsp;Each&nbsp;file&nbsp;will&nbsp;be&nbsp;represented&nbsp;with&nbsp;a&nbsp;dictionary&nbsp;in&nbsp;this&nbsp;list.<br>
&nbsp;<br>
Notes<br>
-----<br>
Retrieving&nbsp;file&nbsp;provenance&nbsp;and&nbsp;metadata&nbsp;takes&nbsp;slightly&nbsp;longer&nbsp;time</tt></dd></dl>

<dl><dt><a name="MetaCatClient-remove_dataset"><strong>remove_dataset</strong></a>(self, dataset)</dt><dd><tt>Remove&nbsp;a&nbsp;dataset.&nbsp;Requires&nbsp;client&nbsp;authentication.<br>
&nbsp;<br>
Arguments<br>
---------<br>
dataset&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;"namespace:name"</tt></dd></dl>

<dl><dt><a name="MetaCatClient-remove_files"><strong>remove_files</strong></a>(self, dataset, file_list=None, namespace=None, query=None)</dt><dd><tt>Remove&nbsp;files&nbsp;from&nbsp;a&nbsp;dataset.&nbsp;Requires&nbsp;client&nbsp;authentication.<br>
&nbsp;<br>
Arguments<br>
---------<br>
dataset&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;"namespace:name"&nbsp;or&nbsp;"name",&nbsp;if&nbsp;namespace&nbsp;argument&nbsp;is&nbsp;given<br>
query&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;MQL&nbsp;query&nbsp;to&nbsp;run&nbsp;and&nbsp;add&nbsp;files&nbsp;matching&nbsp;the&nbsp;query<br>
file_list&nbsp;:&nbsp;list<br>
&nbsp;&nbsp;&nbsp;&nbsp;List&nbsp;of&nbsp;dictionaries,&nbsp;one&nbsp;dictionary&nbsp;per&nbsp;file.&nbsp;Each&nbsp;dictionary&nbsp;must&nbsp;contain&nbsp;either&nbsp;a&nbsp;file&nbsp;id<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;..&nbsp;code-block::&nbsp;python<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;"fid":&nbsp;"abcd12345"&nbsp;}<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;or&nbsp;namespace/name:<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;..&nbsp;code-block::&nbsp;python<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;"name":&nbsp;"filename.data",&nbsp;"namespace":&nbsp;"my_namespace"&nbsp;}<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;or&nbsp;DID:<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;..&nbsp;code-block::&nbsp;python<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{&nbsp;"did":&nbsp;"my_namespace:filename.data"&nbsp;}<br>
&nbsp;<br>
namespace&nbsp;:&nbsp;str,&nbsp;optional<br>
&nbsp;&nbsp;&nbsp;&nbsp;Default&nbsp;namespace.&nbsp;If&nbsp;a&nbsp;``file_list``&nbsp;item&nbsp;is&nbsp;specified&nbsp;with&nbsp;a&nbsp;name&nbsp;without&nbsp;a&nbsp;namespace,&nbsp;the&nbsp;``default&nbsp;namespace``<br>
&nbsp;&nbsp;&nbsp;&nbsp;will&nbsp;be&nbsp;used.<br>
&nbsp;<br>
Returns<br>
-------<br>
int<br>
&nbsp;&nbsp;&nbsp;&nbsp;actual&nbsp;number&nbsp;of&nbsp;files&nbsp;removed&nbsp;from&nbsp;the&nbsp;dataset<br>
&nbsp;<br>
Notes<br>
-----<br>
Either&nbsp;``file_list``&nbsp;or&nbsp;``query``&nbsp;must&nbsp;be&nbsp;specified,&nbsp;but&nbsp;not&nbsp;both</tt></dd></dl>

<dl><dt><a name="MetaCatClient-resfresh_token"><strong>resfresh_token</strong></a>(self)</dt></dl>

<dl><dt><a name="MetaCatClient-retire_file"><strong>retire_file</strong></a>(self, did=None, namespace=None, name=None, fid=None, retire=True)</dt><dd><tt>Modify&nbsp;retired&nbsp;status&nbsp;of&nbsp;the&nbsp;file.&nbsp;Retured&nbsp;file&nbsp;remains&nbsp;in&nbsp;the&nbsp;database,&nbsp;"occupies"&nbsp;the&nbsp;name&nbsp;in&nbsp;the&nbsp;namespace,&nbsp;but<br>
id&nbsp;not&nbsp;visible&nbsp;to&nbsp;normal&nbsp;queries.&nbsp;Retired&nbsp;file&nbsp;can&nbsp;be&nbsp;brought&nbsp;back&nbsp;to&nbsp;normal&nbsp;using&nbsp;this&nbsp;method&nbsp;too.<br>
&nbsp;<br>
If&nbsp;you&nbsp;need&nbsp;to&nbsp;completely&nbsp;remove&nbsp;the&nbsp;file,&nbsp;use&nbsp;`delete_file`&nbsp;method.<br>
&nbsp;<br>
Arguments<br>
---------<br>
did&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;"namespace:name"<br>
fid&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;id<br>
namespace&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;namespace<br>
name&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;name<br>
retire&nbsp;:&nbsp;bool<br>
&nbsp;&nbsp;&nbsp;&nbsp;whether&nbsp;the&nbsp;file&nbsp;should&nbsp;be&nbsp;retired<br>
&nbsp;<br>
Returns<br>
-------<br>
dict<br>
&nbsp;&nbsp;&nbsp;&nbsp;Dictionary&nbsp;with&nbsp;updated&nbsp;file&nbsp;information</tt></dd></dl>

<dl><dt><a name="MetaCatClient-sanitize"><strong>sanitize</strong></a>(self, *words, **kw)</dt></dl>

<dl><dt><a name="MetaCatClient-search_named_queries"><strong>search_named_queries</strong></a>(self, query)</dt><dd><tt>Run&nbsp;MQL&nbsp;query&nbsp;for&nbsp;named&nbsp;queries<br>
&nbsp;<br>
Arguments<br>
---------<br>
query&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Query&nbsp;in&nbsp;MQL<br>
&nbsp;<br>
Returns<br>
-------<br>
list&nbsp;of&nbsp;dicts<br>
&nbsp;&nbsp;&nbsp;&nbsp;The&nbsp;list&nbsp;contains&nbsp;one&nbsp;dictionary&nbsp;per&nbsp;matching&nbsp;named&nbsp;query&nbsp;with&nbsp;the&nbsp;query&nbsp;information.</tt></dd></dl>

<dl><dt><a name="MetaCatClient-simulate_503"><strong>simulate_503</strong></a>(self)</dt></dl>

<dl><dt><a name="MetaCatClient-update_dataset"><strong>update_dataset</strong></a>(self, dataset, metadata=None, mode='update', frozen=None, monotonic=None, description=None)</dt><dd><tt>Update&nbsp;dataset.&nbsp;Requires&nbsp;client&nbsp;authentication.<br>
&nbsp;<br>
Arguments<br>
---------<br>
dataset&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;"namespace:name"<br>
metadata&nbsp;:&nbsp;dict&nbsp;or&nbsp;None<br>
&nbsp;&nbsp;&nbsp;&nbsp;New&nbsp;metadata&nbsp;values,&nbsp;or,&nbsp;if&nbsp;None,&nbsp;leave&nbsp;the&nbsp;metadata&nbsp;unchanged<br>
mode:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Either&nbsp;``"update"``&nbsp;or&nbsp;``"replace"``.&nbsp;If&nbsp;``"update"``,&nbsp;metadata&nbsp;will&nbsp;be&nbsp;updated&nbsp;with&nbsp;new&nbsp;values.&nbsp;If&nbsp;``"replace"``,<br>
&nbsp;&nbsp;&nbsp;&nbsp;metadata&nbsp;will&nbsp;be&nbsp;replaced&nbsp;with&nbsp;new&nbsp;values.<br>
&nbsp;&nbsp;&nbsp;&nbsp;If&nbsp;``metadata``&nbsp;is&nbsp;None,&nbsp;``mode``&nbsp;is&nbsp;ignored<br>
frozen:&nbsp;boolean&nbsp;or&nbsp;None<br>
&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;boolean,&nbsp;new&nbsp;value&nbsp;for&nbsp;the&nbsp;flag.&nbsp;If&nbsp;None,&nbsp;leave&nbsp;it&nbsp;unchanged<br>
monotonic:&nbsp;boolean&nbsp;or&nbsp;None<br>
&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;boolean,&nbsp;new&nbsp;value&nbsp;for&nbsp;the&nbsp;flag.&nbsp;If&nbsp;None,&nbsp;leave&nbsp;it&nbsp;unchanged<br>
description:&nbsp;str&nbsp;or&nbsp;None<br>
&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;str,&nbsp;new&nbsp;dataset&nbsp;description.&nbsp;If&nbsp;None,&nbsp;leave&nbsp;the&nbsp;description&nbsp;unchanged<br>
&nbsp;<br>
Returns<br>
-------<br>
dict<br>
&nbsp;&nbsp;&nbsp;&nbsp;dictionary&nbsp;with&nbsp;new&nbsp;dataset&nbsp;information</tt></dd></dl>

<dl><dt><a name="MetaCatClient-update_file"><strong>update_file</strong></a>(self, did=None, namespace=None, name=None, fid=None, replace=False, size=None, checksums=None, parents=None, children=None, metadata=None)</dt><dd><tt>Arguments<br>
---------<br>
did&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;"namespace:name"<br>
fid&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;id<br>
namespace&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;namespace<br>
name&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;name<br>
replace&nbsp;:&nbsp;bool<br>
&nbsp;&nbsp;&nbsp;&nbsp;If&nbsp;True,&nbsp;the&nbsp;specified&nbsp;attribute&nbsp;values&nbsp;will&nbsp;be&nbsp;replaced&nbsp;with&nbsp;new&nbsp;values.&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;Otherwise&nbsp;added&nbsp;(for&nbsp;parents&nbsp;and&nbsp;children)&nbsp;and&nbsp;updated&nbsp;(for&nbsp;checksums&nbsp;and&nbsp;metadata)<br>
size&nbsp;:&nbsp;int&nbsp;&gt;=&nbsp;0<br>
&nbsp;&nbsp;&nbsp;&nbsp;file&nbsp;size,&nbsp;optional<br>
checksums&nbsp;:&nbsp;dict<br>
&nbsp;&nbsp;&nbsp;&nbsp;checksum&nbsp;values,&nbsp;optional<br>
parents&nbsp;:&nbsp;list<br>
&nbsp;&nbsp;&nbsp;&nbsp;list&nbsp;of&nbsp;parent&nbsp;file&nbsp;ids,&nbsp;optional<br>
children&nbsp;:&nbsp;list<br>
&nbsp;&nbsp;&nbsp;&nbsp;list&nbsp;of&nbsp;child&nbsp;file&nbsp;ids,&nbsp;optional<br>
metadata&nbsp;:&nbsp;dict<br>
&nbsp;&nbsp;&nbsp;&nbsp;dictionary&nbsp;with&nbsp;metadata&nbsp;to&nbsp;update&nbsp;or&nbsp;replace,&nbsp;optional<br>
&nbsp;<br>
Returns<br>
-------<br>
dict<br>
&nbsp;&nbsp;&nbsp;&nbsp;Dictionary&nbsp;with&nbsp;updated&nbsp;file&nbsp;information</tt></dd></dl>

<dl><dt><a name="MetaCatClient-update_file_meta"><strong>update_file_meta</strong></a>(self, metadata, files=None, names=None, fids=None, namespace=None, dids=None, mode='update')</dt><dd><tt>Updates&nbsp;metadata&nbsp;for&nbsp;existing&nbsp;files.&nbsp;Requires&nbsp;client&nbsp;authentication.<br>
&nbsp;<br>
**DEPRECATED**&nbsp;*<a href="#MetaCatClient-update_file">update_file</a>()&nbsp;should&nbsp;be&nbsp;used&nbsp;instead*<br>
&nbsp;<br>
Arguments<br>
---------<br>
metadata&nbsp;:&nbsp;dict<br>
&nbsp;&nbsp;&nbsp;&nbsp;see&nbsp;Notes<br>
files&nbsp;:&nbsp;list&nbsp;of&nbsp;dicts<br>
&nbsp;&nbsp;&nbsp;&nbsp;Each&nbsp;dict&nbsp;specifies&nbsp;a&nbsp;file.&nbsp;See&nbsp;Notes<br>
names&nbsp;:&nbsp;list&nbsp;of&nbsp;strings<br>
&nbsp;&nbsp;&nbsp;&nbsp;List&nbsp;of&nbsp;file&nbsp;names.&nbsp;Requires&nbsp;namespace&nbsp;to&nbsp;be&nbsp;specified<br>
dids&nbsp;:&nbsp;list&nbsp;of&nbsp;strings<br>
&nbsp;&nbsp;&nbsp;&nbsp;List&nbsp;of&nbsp;DIDs&nbsp;("namespace:name")&nbsp;strings<br>
fids&nbsp;:&nbsp;list&nbsp;of&nbsp;strings<br>
&nbsp;&nbsp;&nbsp;&nbsp;List&nbsp;of&nbsp;file&nbsp;ids.&nbsp;The&nbsp;list&nbsp;of&nbsp;files&nbsp;can&nbsp;be&nbsp;specified&nbsp;with&nbsp;``fids``&nbsp;or&nbsp;with&nbsp;``names``&nbsp;argument,&nbsp;but&nbsp;not<br>
&nbsp;&nbsp;&nbsp;&nbsp;both.<br>
namespace&nbsp;:&nbsp;string<br>
&nbsp;&nbsp;&nbsp;&nbsp;Default&nbsp;namespace<br>
mode&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Either&nbsp;``"update"``&nbsp;(default)&nbsp;or&nbsp;``"replace"``.&nbsp;If&nbsp;mode&nbsp;is&nbsp;``"update"``,&nbsp;existing&nbsp;metadata&nbsp;will&nbsp;be&nbsp;updated&nbsp;with<br>
&nbsp;&nbsp;&nbsp;&nbsp;values&nbsp;in&nbsp;``metadata``.&nbsp;If&nbsp;``"replace"``,&nbsp;then&nbsp;new&nbsp;values&nbsp;will&nbsp;replace&nbsp;existing&nbsp;metadata.&nbsp;Also,&nbsp;see&nbsp;notes&nbsp;below.<br>
&nbsp;<br>
Returns<br>
-------<br>
list<br>
&nbsp;&nbsp;&nbsp;&nbsp;list&nbsp;of&nbsp;dictionaries,&nbsp;one&nbsp;dictionary&nbsp;per&nbsp;file&nbsp;with&nbsp;file&nbsp;ids:&nbsp;{&nbsp;"fid":&nbsp;"..."&nbsp;}<br>
&nbsp;<br>
&nbsp;<br>
Notes<br>
-----<br>
This&nbsp;method&nbsp;can&nbsp;be&nbsp;be&nbsp;used&nbsp;to&nbsp;apply&nbsp;common&nbsp;metadata&nbsp;changes&nbsp;to&nbsp;a&nbsp;list&nbsp;of&nbsp;files.&nbsp;This&nbsp;method&nbsp;**can&nbsp;not**&nbsp;be&nbsp;used&nbsp;to&nbsp;update<br>
file&nbsp;provenance&nbsp;information.<br>
&nbsp;<br>
The``metadata``&nbsp;argument&nbsp;is&nbsp;used&nbsp;to&nbsp;specify&nbsp;the&nbsp;common&nbsp;changes&nbsp;to&nbsp;the&nbsp;metadata&nbsp;to&nbsp;apply&nbsp;to&nbsp;multiple&nbsp;files.<br>
The&nbsp;``metadata``&nbsp;dictionary&nbsp;will&nbsp;be&nbsp;used&nbsp;to&nbsp;either&nbsp;update&nbsp;existing&nbsp;metadata&nbsp;of&nbsp;listed&nbsp;files&nbsp;(if&nbsp;``mode="update"``)&nbsp;or<br>
replace&nbsp;it&nbsp;(if&nbsp;``mode="replace"``).<br>
&nbsp;<br>
Files&nbsp;to&nbsp;update&nbsp;have&nbsp;to&nbsp;be&nbsp;specified&nbsp;in&nbsp;one&nbsp;of&nbsp;the&nbsp;following&nbsp;ways:<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;files&nbsp;=&nbsp;[list&nbsp;of&nbsp;dicts]&nbsp;-&nbsp;each&nbsp;dict&nbsp;must&nbsp;be&nbsp;in&nbsp;one&nbsp;of&nbsp;the&nbsp;following&nbsp;formats:<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;{"fid":"&lt;file&nbsp;id&gt;"}&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;{"namespace":"&lt;file&nbsp;namespace&gt;",&nbsp;"name":"&lt;file&nbsp;name&gt;"}&nbsp;-&nbsp;namespace&nbsp;is&nbsp;optional.&nbsp;Default:&nbsp;the&nbsp;value&nbsp;of&nbsp;the&nbsp;"namespace"&nbsp;method&nbsp;argument<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;{"did":"&lt;file&nbsp;namespace&gt;:&lt;file&nbsp;name&gt;"}&nbsp;<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;dids&nbsp;=&nbsp;[list&nbsp;of&nbsp;file&nbsp;DIDs]<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;names&nbsp;=&nbsp;[list&nbsp;of&nbsp;file&nbsp;names]&nbsp;-&nbsp;"namespace"&nbsp;argument&nbsp;method&nbsp;must&nbsp;be&nbsp;used&nbsp;to&nbsp;specify&nbsp;the&nbsp;common&nbsp;namespace<br>
&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;fids&nbsp;=&nbsp;[list&nbsp;of&nbsp;file&nbsp;ids]</tt></dd></dl>

<dl><dt><a name="MetaCatClient-wait_queries"><strong>wait_queries</strong></a>(self)</dt><dd><tt>Wait&nbsp;for&nbsp;all&nbsp;issued&nbsp;asynchronous&nbsp;queries&nbsp;to&nbsp;complete</tt></dd></dl>

<hr>
Readonly properties defined here:<br>
<dl><dt><strong>async_queue</strong></dt>
</dl>
<hr>
Data and other attributes defined here:<br>
<dl><dt><strong>Version</strong> = '1.0'</dl>

<hr>
Methods inherited from <a href="webapi.html#HTTPClient">HTTPClient</a>:<br>
<dl><dt><a name="MetaCatClient-get_json"><strong>get_json</strong></a>(self, uri_suffix)</dt></dl>

<dl><dt><a name="MetaCatClient-get_json_stream"><strong>get_json_stream</strong></a>(self, uri_suffix)</dt></dl>

<dl><dt><a name="MetaCatClient-get_text"><strong>get_text</strong></a>(self, uri_suffix)</dt></dl>

<dl><dt><a name="MetaCatClient-post_json"><strong>post_json</strong></a>(self, uri_suffix, data)</dt></dl>

<dl><dt><a name="MetaCatClient-post_text"><strong>post_text</strong></a>(self, uri_suffix, data)</dt></dl>

<dl><dt><a name="MetaCatClient-retry_request"><strong>retry_request</strong></a>(self, method, url, timeout=None, **args)</dt><dd><tt>Implements&nbsp;the&nbsp;functionality&nbsp;to&nbsp;retry&nbsp;on&nbsp;503&nbsp;response&nbsp;with&nbsp;random&nbsp;exponentially&nbsp;growing&nbsp;delay<br>
Use&nbsp;timemout&nbsp;=&nbsp;0&nbsp;to&nbsp;try&nbsp;the&nbsp;request&nbsp;exactly&nbsp;once<br>
Returns&nbsp;the&nbsp;response&nbsp;with&nbsp;status=503&nbsp;on&nbsp;timeout</tt></dd></dl>

<dl><dt><a name="MetaCatClient-send_request"><strong>send_request</strong></a>(self, method, uri_suffix, headers=None, timeout=None, **args)</dt></dl>

<dl><dt><a name="MetaCatClient-unpack_json"><strong>unpack_json</strong></a>(self, json_text)</dt></dl>

<dl><dt><a name="MetaCatClient-unpack_json_data"><strong>unpack_json_data</strong></a>(self, response)</dt></dl>

<dl><dt><a name="MetaCatClient-unpack_json_seq"><strong>unpack_json_seq</strong></a>(self, response)</dt></dl>

<hr>
Data descriptors inherited from <a href="webapi.html#HTTPClient">HTTPClient</a>:<br>
<dl><dt><strong>__dict__</strong></dt>
<dd><tt>dictionary&nbsp;for&nbsp;instance&nbsp;variables&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
<dl><dt><strong>__weakref__</strong></dt>
<dd><tt>list&nbsp;of&nbsp;weak&nbsp;references&nbsp;to&nbsp;the&nbsp;object&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
<hr>
Data and other attributes inherited from <a href="webapi.html#HTTPClient">HTTPClient</a>:<br>
<dl><dt><strong>DefaultTimeout</strong> = 1800.0</dl>

<dl><dt><strong>InitialRetry</strong> = 1.0</dl>

<dl><dt><strong>RS</strong> = b'\x1e'</dl>

<dl><dt><strong>RetryExponent</strong> = 1.5</dl>

<hr>
Methods inherited from <a href="metacat.common.auth_client.html#TokenAuthClientMixin">metacat.common.auth_client.TokenAuthClientMixin</a>:<br>
<dl><dt><a name="MetaCatClient-auth_headers"><strong>auth_headers</strong></a>(self)</dt></dl>

<dl><dt><a name="MetaCatClient-auth_info"><strong>auth_info</strong></a>(self)</dt><dd><tt>Returns&nbsp;information&nbsp;about&nbsp;current&nbsp;authentication&nbsp;token.<br>
&nbsp;<br>
Returns<br>
-------<br>
str<br>
&nbsp;&nbsp;&nbsp;&nbsp;username&nbsp;of&nbsp;the&nbsp;authenticated&nbsp;user<br>
numeric<br>
&nbsp;&nbsp;&nbsp;&nbsp;token&nbsp;expiration&nbsp;timestamp</tt></dd></dl>

<dl><dt><a name="MetaCatClient-login_digest"><strong>login_digest</strong></a>(self, username, password, save_token=False)</dt><dd><tt>Performs&nbsp;password-based&nbsp;authentication&nbsp;and&nbsp;stores&nbsp;the&nbsp;authentication&nbsp;token&nbsp;locally.<br>
&nbsp;<br>
Parameters<br>
----------<br>
username&nbsp;:&nbsp;str<br>
password&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Password&nbsp;is&nbsp;not&nbsp;sent&nbsp;over&nbsp;the&nbsp;network.&nbsp;It&nbsp;is&nbsp;hashed&nbsp;and&nbsp;then&nbsp;used&nbsp;for&nbsp;digest&nbsp;authentication&nbsp;(:rfc:`2617`).<br>
&nbsp;<br>
Returns<br>
-------<br>
str<br>
&nbsp;&nbsp;&nbsp;&nbsp;username&nbsp;of&nbsp;the&nbsp;authenticated&nbsp;user&nbsp;(same&nbsp;as&nbsp;``usernme``&nbsp;argument)<br>
numeric<br>
&nbsp;&nbsp;&nbsp;&nbsp;token&nbsp;expiration&nbsp;timestamp</tt></dd></dl>

<dl><dt><a name="MetaCatClient-login_ldap"><strong>login_ldap</strong></a>(self, username, password)</dt><dd><tt>Performs&nbsp;password-based&nbsp;authentication&nbsp;and&nbsp;stores&nbsp;the&nbsp;authentication&nbsp;token&nbsp;locally&nbsp;using&nbsp;LDAP.<br>
&nbsp;<br>
Parameters<br>
----------<br>
username&nbsp;:&nbsp;str<br>
password&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Password&nbsp;<br>
&nbsp;<br>
Returns<br>
-------<br>
str<br>
&nbsp;&nbsp;&nbsp;&nbsp;username&nbsp;of&nbsp;the&nbsp;authenticated&nbsp;user&nbsp;(same&nbsp;as&nbsp;``usernme``&nbsp;argument)<br>
numeric<br>
&nbsp;&nbsp;&nbsp;&nbsp;token&nbsp;expiration&nbsp;timestamp</tt></dd></dl>

<dl><dt><a name="MetaCatClient-login_password"><strong>login_password</strong></a>(self, username, password)</dt><dd><tt>Combines&nbsp;LDAP&nbsp;and&nbsp;:rfc:`2617`&nbsp;digest&nbsp;authentication&nbsp;by&nbsp;calling&nbsp;`login_ldap`&nbsp;first&nbsp;and&nbsp;then,&nbsp;if&nbsp;it&nbsp;fails,&nbsp;`ldap_digest`&nbsp;methods<br>
&nbsp;<br>
Parameters<br>
----------<br>
username&nbsp;:&nbsp;str<br>
password&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Password&nbsp;<br>
&nbsp;<br>
Returns<br>
-------<br>
str<br>
&nbsp;&nbsp;&nbsp;&nbsp;username&nbsp;of&nbsp;the&nbsp;authenticated&nbsp;user&nbsp;(same&nbsp;as&nbsp;``usernme``&nbsp;argument)<br>
numeric<br>
&nbsp;&nbsp;&nbsp;&nbsp;token&nbsp;expiration&nbsp;timestamp</tt></dd></dl>

<dl><dt><a name="MetaCatClient-login_token"><strong>login_token</strong></a>(self, username, encoded_token)</dt><dd><tt>Authenticate&nbsp;using&nbsp;a&nbsp;JWT&nbsp;or&nbsp;a&nbsp;SciToken.<br>
&nbsp;<br>
Parameters<br>
----------<br>
username&nbsp;:&nbsp;str<br>
encoded_token&nbsp;:&nbsp;str&nbsp;or&nbsp;bytes<br>
&nbsp;<br>
Returns<br>
-------<br>
str<br>
&nbsp;&nbsp;&nbsp;&nbsp;username&nbsp;of&nbsp;the&nbsp;authenticated&nbsp;user&nbsp;(same&nbsp;as&nbsp;``usernme``&nbsp;argument)<br>
numeric<br>
&nbsp;&nbsp;&nbsp;&nbsp;authentication&nbsp;expiration&nbsp;timestamp</tt></dd></dl>

<dl><dt><a name="MetaCatClient-login_x509"><strong>login_x509</strong></a>(self, username, cert, key=None)</dt><dd><tt>Performs&nbsp;X.509&nbsp;authentication&nbsp;and&nbsp;stores&nbsp;the&nbsp;authentication&nbsp;token&nbsp;locally.<br>
&nbsp;<br>
Parameters<br>
----------<br>
username&nbsp;:&nbsp;str<br>
cert&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Path&nbsp;to&nbsp;the&nbsp;file&nbsp;with&nbsp;the&nbsp;X.509&nbsp;certificate&nbsp;or&nbsp;the&nbsp;certificate&nbsp;and&nbsp;private&nbsp;key<br>
key&nbsp;:&nbsp;str<br>
&nbsp;&nbsp;&nbsp;&nbsp;Path&nbsp;to&nbsp;the&nbsp;file&nbsp;with&nbsp;the&nbsp;X.509&nbsp;private&nbsp;key<br>
&nbsp;<br>
&nbsp;<br>
Returns<br>
-------<br>
str<br>
&nbsp;&nbsp;&nbsp;&nbsp;username&nbsp;of&nbsp;the&nbsp;authenticated&nbsp;user&nbsp;(same&nbsp;as&nbsp;``usernme``&nbsp;argument)<br>
numeric<br>
&nbsp;&nbsp;&nbsp;&nbsp;token&nbsp;expiration&nbsp;timestamp</tt></dd></dl>

<dl><dt><a name="MetaCatClient-my_x509_dn"><strong>my_x509_dn</strong></a>(self, cert, key=None)</dt></dl>

<dl><dt><a name="MetaCatClient-token"><strong>token</strong></a>(self)</dt></dl>

<dl><dt><a name="MetaCatClient-tokens_saved"><strong>tokens_saved</strong></a>(self)</dt></dl>

</td></tr></table> <p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ffc8d8">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#000000" face="helvetica, arial"><a name="NotFoundError">class <strong>NotFoundError</strong></a>(<a href="webapi.html#WebAPIError">WebAPIError</a>)</font></td></tr>
    
<tr bgcolor="#ffc8d8"><td rowspan=2><tt>&nbsp;&nbsp;&nbsp;</tt></td>
<td colspan=2><tt><a href="#NotFoundError">NotFoundError</a>(url,&nbsp;response=None,&nbsp;message=None)<br>
&nbsp;<br>
<br>&nbsp;</tt></td></tr>
<tr><td>&nbsp;</td>
<td width="100%"><dl><dt>Method resolution order:</dt>
<dd><a href="webapi.html#NotFoundError">NotFoundError</a></dd>
<dd><a href="webapi.html#WebAPIError">WebAPIError</a></dd>
<dd><a href="webapi.html#MCError">MCError</a></dd>
<dd><a href="builtins.html#Exception">builtins.Exception</a></dd>
<dd><a href="builtins.html#BaseException">builtins.BaseException</a></dd>
<dd><a href="builtins.html#object">builtins.object</a></dd>
</dl>
<hr>
Data and other attributes defined here:<br>
<dl><dt><strong>Headline</strong> = 'Object not found'</dl>

<hr>
Methods inherited from <a href="webapi.html#WebAPIError">WebAPIError</a>:<br>
<dl><dt><a name="NotFoundError-__init__"><strong>__init__</strong></a>(self, url, response=None, message=None)</dt><dd><tt>Initialize&nbsp;self.&nbsp;&nbsp;See&nbsp;help(type(self))&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<dl><dt><a name="NotFoundError-__str__"><strong>__str__</strong></a>(self)</dt><dd><tt>Return&nbsp;str(self).</tt></dd></dl>

<dl><dt><a name="NotFoundError-json"><strong>json</strong></a>(self)</dt></dl>

<hr>
Data descriptors inherited from <a href="webapi.html#MCError">MCError</a>:<br>
<dl><dt><strong>__weakref__</strong></dt>
<dd><tt>list&nbsp;of&nbsp;weak&nbsp;references&nbsp;to&nbsp;the&nbsp;object&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
<hr>
Static methods inherited from <a href="builtins.html#Exception">builtins.Exception</a>:<br>
<dl><dt><a name="NotFoundError-__new__"><strong>__new__</strong></a>(*args, **kwargs)<font color="#909090"><font face="helvetica, arial"> from <a href="builtins.html#type">builtins.type</a></font></font></dt><dd><tt>Create&nbsp;and&nbsp;return&nbsp;a&nbsp;new&nbsp;<a href="builtins.html#object">object</a>.&nbsp;&nbsp;See&nbsp;help(type)&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<hr>
Methods inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><a name="NotFoundError-__delattr__"><strong>__delattr__</strong></a>(self, name, /)</dt><dd><tt>Implement&nbsp;delattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="NotFoundError-__getattribute__"><strong>__getattribute__</strong></a>(self, name, /)</dt><dd><tt>Return&nbsp;getattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="NotFoundError-__reduce__"><strong>__reduce__</strong></a>(...)</dt><dd><tt>Helper&nbsp;for&nbsp;pickle.</tt></dd></dl>

<dl><dt><a name="NotFoundError-__repr__"><strong>__repr__</strong></a>(self, /)</dt><dd><tt>Return&nbsp;repr(self).</tt></dd></dl>

<dl><dt><a name="NotFoundError-__setattr__"><strong>__setattr__</strong></a>(self, name, value, /)</dt><dd><tt>Implement&nbsp;setattr(self,&nbsp;name,&nbsp;value).</tt></dd></dl>

<dl><dt><a name="NotFoundError-__setstate__"><strong>__setstate__</strong></a>(...)</dt></dl>

<dl><dt><a name="NotFoundError-with_traceback"><strong>with_traceback</strong></a>(...)</dt><dd><tt><a href="builtins.html#Exception">Exception</a>.<a href="#NotFoundError-with_traceback">with_traceback</a>(tb)&nbsp;--<br>
set&nbsp;self.<strong>__traceback__</strong>&nbsp;to&nbsp;tb&nbsp;and&nbsp;return&nbsp;self.</tt></dd></dl>

<hr>
Data descriptors inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><strong>__cause__</strong></dt>
<dd><tt>exception&nbsp;cause</tt></dd>
</dl>
<dl><dt><strong>__context__</strong></dt>
<dd><tt>exception&nbsp;context</tt></dd>
</dl>
<dl><dt><strong>__dict__</strong></dt>
</dl>
<dl><dt><strong>__suppress_context__</strong></dt>
</dl>
<dl><dt><strong>__traceback__</strong></dt>
</dl>
<dl><dt><strong>args</strong></dt>
</dl>
</td></tr></table> <p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ffc8d8">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#000000" face="helvetica, arial"><a name="PermissionDeniedError">class <strong>PermissionDeniedError</strong></a>(<a href="webapi.html#WebAPIError">WebAPIError</a>)</font></td></tr>
    
<tr bgcolor="#ffc8d8"><td rowspan=2><tt>&nbsp;&nbsp;&nbsp;</tt></td>
<td colspan=2><tt><a href="#PermissionDeniedError">PermissionDeniedError</a>(url,&nbsp;response=None,&nbsp;message=None)<br>
&nbsp;<br>
<br>&nbsp;</tt></td></tr>
<tr><td>&nbsp;</td>
<td width="100%"><dl><dt>Method resolution order:</dt>
<dd><a href="webapi.html#PermissionDeniedError">PermissionDeniedError</a></dd>
<dd><a href="webapi.html#WebAPIError">WebAPIError</a></dd>
<dd><a href="webapi.html#MCError">MCError</a></dd>
<dd><a href="builtins.html#Exception">builtins.Exception</a></dd>
<dd><a href="builtins.html#BaseException">builtins.BaseException</a></dd>
<dd><a href="builtins.html#object">builtins.object</a></dd>
</dl>
<hr>
Data and other attributes defined here:<br>
<dl><dt><strong>Headline</strong> = 'Permission denied'</dl>

<hr>
Methods inherited from <a href="webapi.html#WebAPIError">WebAPIError</a>:<br>
<dl><dt><a name="PermissionDeniedError-__init__"><strong>__init__</strong></a>(self, url, response=None, message=None)</dt><dd><tt>Initialize&nbsp;self.&nbsp;&nbsp;See&nbsp;help(type(self))&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<dl><dt><a name="PermissionDeniedError-__str__"><strong>__str__</strong></a>(self)</dt><dd><tt>Return&nbsp;str(self).</tt></dd></dl>

<dl><dt><a name="PermissionDeniedError-json"><strong>json</strong></a>(self)</dt></dl>

<hr>
Data descriptors inherited from <a href="webapi.html#MCError">MCError</a>:<br>
<dl><dt><strong>__weakref__</strong></dt>
<dd><tt>list&nbsp;of&nbsp;weak&nbsp;references&nbsp;to&nbsp;the&nbsp;object&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
<hr>
Static methods inherited from <a href="builtins.html#Exception">builtins.Exception</a>:<br>
<dl><dt><a name="PermissionDeniedError-__new__"><strong>__new__</strong></a>(*args, **kwargs)<font color="#909090"><font face="helvetica, arial"> from <a href="builtins.html#type">builtins.type</a></font></font></dt><dd><tt>Create&nbsp;and&nbsp;return&nbsp;a&nbsp;new&nbsp;<a href="builtins.html#object">object</a>.&nbsp;&nbsp;See&nbsp;help(type)&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<hr>
Methods inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><a name="PermissionDeniedError-__delattr__"><strong>__delattr__</strong></a>(self, name, /)</dt><dd><tt>Implement&nbsp;delattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="PermissionDeniedError-__getattribute__"><strong>__getattribute__</strong></a>(self, name, /)</dt><dd><tt>Return&nbsp;getattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="PermissionDeniedError-__reduce__"><strong>__reduce__</strong></a>(...)</dt><dd><tt>Helper&nbsp;for&nbsp;pickle.</tt></dd></dl>

<dl><dt><a name="PermissionDeniedError-__repr__"><strong>__repr__</strong></a>(self, /)</dt><dd><tt>Return&nbsp;repr(self).</tt></dd></dl>

<dl><dt><a name="PermissionDeniedError-__setattr__"><strong>__setattr__</strong></a>(self, name, value, /)</dt><dd><tt>Implement&nbsp;setattr(self,&nbsp;name,&nbsp;value).</tt></dd></dl>

<dl><dt><a name="PermissionDeniedError-__setstate__"><strong>__setstate__</strong></a>(...)</dt></dl>

<dl><dt><a name="PermissionDeniedError-with_traceback"><strong>with_traceback</strong></a>(...)</dt><dd><tt><a href="builtins.html#Exception">Exception</a>.<a href="#PermissionDeniedError-with_traceback">with_traceback</a>(tb)&nbsp;--<br>
set&nbsp;self.<strong>__traceback__</strong>&nbsp;to&nbsp;tb&nbsp;and&nbsp;return&nbsp;self.</tt></dd></dl>

<hr>
Data descriptors inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><strong>__cause__</strong></dt>
<dd><tt>exception&nbsp;cause</tt></dd>
</dl>
<dl><dt><strong>__context__</strong></dt>
<dd><tt>exception&nbsp;context</tt></dd>
</dl>
<dl><dt><strong>__dict__</strong></dt>
</dl>
<dl><dt><strong>__suppress_context__</strong></dt>
</dl>
<dl><dt><strong>__traceback__</strong></dt>
</dl>
<dl><dt><strong>args</strong></dt>
</dl>
</td></tr></table> <p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ffc8d8">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#000000" face="helvetica, arial"><a name="ServerReportedError">class <strong>ServerReportedError</strong></a>(<a href="webapi.html#WebAPIError">WebAPIError</a>)</font></td></tr>
    
<tr bgcolor="#ffc8d8"><td rowspan=2><tt>&nbsp;&nbsp;&nbsp;</tt></td>
<td colspan=2><tt><a href="#ServerReportedError">ServerReportedError</a>(url,&nbsp;status_code,&nbsp;type,&nbsp;value)<br>
&nbsp;<br>
<br>&nbsp;</tt></td></tr>
<tr><td>&nbsp;</td>
<td width="100%"><dl><dt>Method resolution order:</dt>
<dd><a href="webapi.html#ServerReportedError">ServerReportedError</a></dd>
<dd><a href="webapi.html#WebAPIError">WebAPIError</a></dd>
<dd><a href="webapi.html#MCError">MCError</a></dd>
<dd><a href="builtins.html#Exception">builtins.Exception</a></dd>
<dd><a href="builtins.html#BaseException">builtins.BaseException</a></dd>
<dd><a href="builtins.html#object">builtins.object</a></dd>
</dl>
<hr>
Methods defined here:<br>
<dl><dt><a name="ServerReportedError-__init__"><strong>__init__</strong></a>(self, url, status_code, type, value)</dt><dd><tt>Initialize&nbsp;self.&nbsp;&nbsp;See&nbsp;help(type(self))&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<hr>
Data and other attributes defined here:<br>
<dl><dt><strong>Headline</strong> = 'Server side application error'</dl>

<hr>
Methods inherited from <a href="webapi.html#WebAPIError">WebAPIError</a>:<br>
<dl><dt><a name="ServerReportedError-__str__"><strong>__str__</strong></a>(self)</dt><dd><tt>Return&nbsp;str(self).</tt></dd></dl>

<dl><dt><a name="ServerReportedError-json"><strong>json</strong></a>(self)</dt></dl>

<hr>
Data descriptors inherited from <a href="webapi.html#MCError">MCError</a>:<br>
<dl><dt><strong>__weakref__</strong></dt>
<dd><tt>list&nbsp;of&nbsp;weak&nbsp;references&nbsp;to&nbsp;the&nbsp;object&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
<hr>
Static methods inherited from <a href="builtins.html#Exception">builtins.Exception</a>:<br>
<dl><dt><a name="ServerReportedError-__new__"><strong>__new__</strong></a>(*args, **kwargs)<font color="#909090"><font face="helvetica, arial"> from <a href="builtins.html#type">builtins.type</a></font></font></dt><dd><tt>Create&nbsp;and&nbsp;return&nbsp;a&nbsp;new&nbsp;<a href="builtins.html#object">object</a>.&nbsp;&nbsp;See&nbsp;help(type)&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<hr>
Methods inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><a name="ServerReportedError-__delattr__"><strong>__delattr__</strong></a>(self, name, /)</dt><dd><tt>Implement&nbsp;delattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="ServerReportedError-__getattribute__"><strong>__getattribute__</strong></a>(self, name, /)</dt><dd><tt>Return&nbsp;getattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="ServerReportedError-__reduce__"><strong>__reduce__</strong></a>(...)</dt><dd><tt>Helper&nbsp;for&nbsp;pickle.</tt></dd></dl>

<dl><dt><a name="ServerReportedError-__repr__"><strong>__repr__</strong></a>(self, /)</dt><dd><tt>Return&nbsp;repr(self).</tt></dd></dl>

<dl><dt><a name="ServerReportedError-__setattr__"><strong>__setattr__</strong></a>(self, name, value, /)</dt><dd><tt>Implement&nbsp;setattr(self,&nbsp;name,&nbsp;value).</tt></dd></dl>

<dl><dt><a name="ServerReportedError-__setstate__"><strong>__setstate__</strong></a>(...)</dt></dl>

<dl><dt><a name="ServerReportedError-with_traceback"><strong>with_traceback</strong></a>(...)</dt><dd><tt><a href="builtins.html#Exception">Exception</a>.<a href="#ServerReportedError-with_traceback">with_traceback</a>(tb)&nbsp;--<br>
set&nbsp;self.<strong>__traceback__</strong>&nbsp;to&nbsp;tb&nbsp;and&nbsp;return&nbsp;self.</tt></dd></dl>

<hr>
Data descriptors inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><strong>__cause__</strong></dt>
<dd><tt>exception&nbsp;cause</tt></dd>
</dl>
<dl><dt><strong>__context__</strong></dt>
<dd><tt>exception&nbsp;context</tt></dd>
</dl>
<dl><dt><strong>__dict__</strong></dt>
</dl>
<dl><dt><strong>__suppress_context__</strong></dt>
</dl>
<dl><dt><strong>__traceback__</strong></dt>
</dl>
<dl><dt><strong>args</strong></dt>
</dl>
</td></tr></table> <p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ffc8d8">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#000000" face="helvetica, arial"><a name="WebAPIError">class <strong>WebAPIError</strong></a>(<a href="webapi.html#MCError">MCError</a>)</font></td></tr>
    
<tr bgcolor="#ffc8d8"><td rowspan=2><tt>&nbsp;&nbsp;&nbsp;</tt></td>
<td colspan=2><tt><a href="#WebAPIError">WebAPIError</a>(url,&nbsp;response=None,&nbsp;message=None)<br>
&nbsp;<br>
<br>&nbsp;</tt></td></tr>
<tr><td>&nbsp;</td>
<td width="100%"><dl><dt>Method resolution order:</dt>
<dd><a href="webapi.html#WebAPIError">WebAPIError</a></dd>
<dd><a href="webapi.html#MCError">MCError</a></dd>
<dd><a href="builtins.html#Exception">builtins.Exception</a></dd>
<dd><a href="builtins.html#BaseException">builtins.BaseException</a></dd>
<dd><a href="builtins.html#object">builtins.object</a></dd>
</dl>
<hr>
Methods defined here:<br>
<dl><dt><a name="WebAPIError-__init__"><strong>__init__</strong></a>(self, url, response=None, message=None)</dt><dd><tt>Initialize&nbsp;self.&nbsp;&nbsp;See&nbsp;help(type(self))&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<dl><dt><a name="WebAPIError-__str__"><strong>__str__</strong></a>(self)</dt><dd><tt>Return&nbsp;str(self).</tt></dd></dl>

<dl><dt><a name="WebAPIError-json"><strong>json</strong></a>(self)</dt></dl>

<hr>
Data and other attributes defined here:<br>
<dl><dt><strong>Headline</strong> = 'MetaCat API error'</dl>

<hr>
Data descriptors inherited from <a href="webapi.html#MCError">MCError</a>:<br>
<dl><dt><strong>__weakref__</strong></dt>
<dd><tt>list&nbsp;of&nbsp;weak&nbsp;references&nbsp;to&nbsp;the&nbsp;object&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
<hr>
Static methods inherited from <a href="builtins.html#Exception">builtins.Exception</a>:<br>
<dl><dt><a name="WebAPIError-__new__"><strong>__new__</strong></a>(*args, **kwargs)<font color="#909090"><font face="helvetica, arial"> from <a href="builtins.html#type">builtins.type</a></font></font></dt><dd><tt>Create&nbsp;and&nbsp;return&nbsp;a&nbsp;new&nbsp;<a href="builtins.html#object">object</a>.&nbsp;&nbsp;See&nbsp;help(type)&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<hr>
Methods inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><a name="WebAPIError-__delattr__"><strong>__delattr__</strong></a>(self, name, /)</dt><dd><tt>Implement&nbsp;delattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="WebAPIError-__getattribute__"><strong>__getattribute__</strong></a>(self, name, /)</dt><dd><tt>Return&nbsp;getattr(self,&nbsp;name).</tt></dd></dl>

<dl><dt><a name="WebAPIError-__reduce__"><strong>__reduce__</strong></a>(...)</dt><dd><tt>Helper&nbsp;for&nbsp;pickle.</tt></dd></dl>

<dl><dt><a name="WebAPIError-__repr__"><strong>__repr__</strong></a>(self, /)</dt><dd><tt>Return&nbsp;repr(self).</tt></dd></dl>

<dl><dt><a name="WebAPIError-__setattr__"><strong>__setattr__</strong></a>(self, name, value, /)</dt><dd><tt>Implement&nbsp;setattr(self,&nbsp;name,&nbsp;value).</tt></dd></dl>

<dl><dt><a name="WebAPIError-__setstate__"><strong>__setstate__</strong></a>(...)</dt></dl>

<dl><dt><a name="WebAPIError-with_traceback"><strong>with_traceback</strong></a>(...)</dt><dd><tt><a href="builtins.html#Exception">Exception</a>.<a href="#WebAPIError-with_traceback">with_traceback</a>(tb)&nbsp;--<br>
set&nbsp;self.<strong>__traceback__</strong>&nbsp;to&nbsp;tb&nbsp;and&nbsp;return&nbsp;self.</tt></dd></dl>

<hr>
Data descriptors inherited from <a href="builtins.html#BaseException">builtins.BaseException</a>:<br>
<dl><dt><strong>__cause__</strong></dt>
<dd><tt>exception&nbsp;cause</tt></dd>
</dl>
<dl><dt><strong>__context__</strong></dt>
<dd><tt>exception&nbsp;context</tt></dd>
</dl>
<dl><dt><strong>__dict__</strong></dt>
</dl>
<dl><dt><strong>__suppress_context__</strong></dt>
</dl>
<dl><dt><strong>__traceback__</strong></dt>
</dl>
<dl><dt><strong>args</strong></dt>
</dl>
</td></tr></table></td></tr></table><p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#eeaa77">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#ffffff" face="helvetica, arial"><big><strong>Functions</strong></big></font></td></tr>
    
<tr><td bgcolor="#eeaa77"><tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</tt></td><td>&nbsp;</td>
<td width="100%"><dl><dt><a name="-parse_name"><strong>parse_name</strong></a>(name, default_namespace=None)</dt></dl>
 <dl><dt><a name="-undid"><strong>undid</strong></a> = parse_name(name, default_namespace=None)</dt></dl>
</td></tr></table><p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#55aa55">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#ffffff" face="helvetica, arial"><big><strong>Data</strong></big></font></td></tr>
    
<tr><td bgcolor="#55aa55"><tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</tt></td><td>&nbsp;</td>
<td width="100%"><strong>INVALID_METADATA_ERROR_CODE</strong> = 488</td></tr></table>
</body></html>