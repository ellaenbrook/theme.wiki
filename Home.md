<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html lang="en">
<head>
   <!--
      Theme   : Cat's Meow 1.05    { http://catsmeow.tumblr.com }
      Author  : Robert Boylan      { http://ninjineer.tumblr.com }
      Platform: Tumblr             { http://www.tumblr.com }
      Terms   : Free for use and alteration, but please acknowledge source
   -->
   <meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1" />

   <meta name="color:PageText" content="#000" />
   <meta name="color:PageBack" content="#fff" />
   <meta name="color:TopLine" content="#000" />
   <meta name="color:Links" content="#900" />
   <meta name="color:PostBack" content="#fff" />
   <meta name="color:SideBack" content="#dfdfbe" />
   <meta name="color:Edges" content="#000" />
   <meta name="color:BlockquoteEdge" content="#888" />

   <meta name="font:Body" content='"arial", "Gill Sans MT", helvetica, arial, sans-serif' />
   
   <meta name="if:Show people I follow" content="1" />
   <meta name="if:Show link for Random post" content="0" />

   <link rel="shortcut icon" href="{Favicon}">
   <link rel="alternate" type="application/rss+xml" href="{RSS}">
   <title>{block:PostTitle}{PostTitle} - {/block:PostTitle}{Title}</title>
   <style type="text/css">
   *
   {
      margin: 0;
      padding: 0;
   }
   
   body
   {
      text-align: center;
      padding: 20px 0;
      color: {color:PageText};
      font-family: {font:Body};
      background: {color:PageBack};
      border-top: 5px solid {color:TopLine};
   }
   
   a
   {
      color: {color:Links};
      text-decoration: none;
   }
   
   h2
   {
      text-align: left;
      margin-bottom: 15px;
      font-size: 18pt;
   }
   
   #container
   {
      margin: 0 auto 0 auto;
      width: 980px;
      border: 0;
      font-size: 10pt;
      line-height: 1.4;
   }
   
   #topside
   {
      background: {color:SideBack};
      width: 300px;
      padding: 5px 5px 10px 5px;
      vertical-align: top;
   }
   
   #botside
   {
      background: {color:SideBack};
      width: 300px;
      padding: 5px 5px 10px 5px;
      vertical-align: bottom;
   }
   
   #posts
   {
      background: {color:PostBack};
      width: 980px;
      text-align: left;
      vertical-align: top;
     
   }
   
   #logname
   {
      margin-bottom: 20px;
      width: 100%;
      border: 0;
   }
   
   #logname-c
   {
      font-size: 22pt;
      font-weight: bold;
      text-align: center;
      padding: 10px 0;
      text-transform: uppercase;
   }
   
   #logname-l
   {
      border-top: 5px solid #000;
      border-bottom: 5px solid #000;
      border-left: 5px solid #000;
      width: 12px;
   }
   
   #logname-r
   {
      border-top: 5px solid #000;
      border-bottom: 5px solid #000;
      border-right: 5px solid #000;
      width: 12px;
   }
   
   #searchtext
   {
      width: 280px;
      border: 1px solid {color:Links};
      margin: 5px 0;
      padding: 3px;
      background: {color:SideBack};
   }
   
   #searchbutt
   {
      border: 0;
      background: {color:SideBack};
      color: {color:Links};
      letter-spacing: 7px;
      text-transform: uppercase;
      font-size: 12pt;
      height: 24px;
   }

   .post
   {
      background: {color:PostBack} url(http://static.tumblr.com/tvrazok/KmFkf13mw/lines.gif) top left repeat-x;
      margin: 0 5px 25px 0;
      padding: 0 10px;
   }
   
   .heading
   {
      background: {color:SideBack} url(http://static.tumblr.com/tvrazok/KmFkf13mw/lines.gif) top left repeat-x;
      margin-bottom: 5px;
      padding: 0 10px;
   }
   
   .space
   {
      margin-top: 75px;
   }
   
   .type
   {
      text-align: center;
      letter-spacing: 7px;
      text-transform: uppercase;
      font-weight: bold;
      font-size: 12pt;
      height: 21px;
    
   }
   
   .type span
   {
      background: {color:PostBack} url(http://static.tumblr.com/tvrazok/tjRkf13lq/bracket-l.gif) top left no-repeat;
      padding-left: 12px;
   }
   
   .type span a, .type span span
   {
      background: {color:PostBack} url(http://static.tumblr.com/tvrazok/HcBkf13m7/bracket-r.gif) top right no-repeat;
      padding-right: 5px;
      padding-left: 15px;
   }
   
   .title
   {
      text-align: center;
      letter-spacing: 7px;
      text-transform: uppercase;
      font-size: 12pt;
      line-height: 24px;
   }
   
   .title span
   {
      background: {color:SideBack} url(http://static.tumblr.com/tvrazok/tjRkf13lq/bracket-l.gif) top left no-repeat;
      padding-left: 12px;
   }
   
   .title span span, .title span a
   {
      background: {color:SideBack} url(http://static.tumblr.com/tvrazok/HcBkf13m7/bracket-r.gif) top right no-repeat;
      padding-right: 5px;
      padding-left: 0;
   }
   
   .when
   {
      text-align: right;
      font-size: 8pt;
      margin-top: -2px;
   }
   
   .center
   {
      text-align: center;
   }
   
   .content
   {
      text-align: left;
   }
   
   .content p
   {
      text-align: justify;
      margin-bottom: 15px;
   }
   
   .content blockquote
   {
      margin: 0 0 15px 20px;
      border-left: 1px solid {color:BlockquoteEdge};
      padding: 5px 0 5px 10px;
   }
   
   .content ul, .content ol
   {
      margin: 0 0  15px 30px;
   }
   
   .image
   {
      text-align: center;
   }
   
   .image img
   {
      margin: 10px 0;
      border: 1px solid {color:Edges};
      padding: 5px;
   }
   
   .image a img
   {
      margin: 10px 0;
      border: 1px solid {color:Links};
      padding: 5px;
   }

   .quote
   {
      margin: 10px auto 0 auto;
      border: 1px solid {color:Edges};
      padding: 5px;
      width: 510px;
      text-align: justify;
   }
   
   .source
   {
      text-align: right;
      margin: 5px 15px 0 15px;
   }
   
   .label
   {
      padding: 0 10px 7px 0;
      vertical-align: top;
      text-align: right;
   }
   
   .line
   {
      vertical-align: top;
      text-align: justify;
      padding-bottom: 7px;
   }
   
   .video
   {
      text-align: center;
      margin: 10px 0;
      border: 1px solid {color:Edges};
      padding: 5px;
   }

   .audio
   {
      text-align: center;
      border: 1px solid {color:Edges};
      margin-right: 20px;
      width: 310px;
      float: left;
   }
   
   .plays
   {
      margin: 5px 0 20px 0;
   }
   
   .tumblrs
   {
      margin-top: 10px;
      text-align: center;
   }
   
   .tumblrs a
   {
      padding: 2px;
   }
   
   .tumblrs a img
   {
      border-color: #900;
   }
   
   /* Notes support */
   ol.notes
   {
      padding: 0px;
      margin: 0px;
      list-style-type: none;
   }
   
   ol.notes li.note
   {
      padding: 7px 20px;
   }
      
   ol.notes li.note a
   {
      border: 0;
   }
   
   ol.notes li.note img.avatar
   {
      vertical-align: -4px;
      margin-right: 5px;
      width: 16px;
      height: 16px;
      border-color: {color:Links};
   }
   
   ol.notes li.note span.action 
   {
   }
      
   ol.notes li.note .answer_content
   {
      font-weight: normal;
   }
   
   ol.notes li.note blockquote
   {
      margin: 10px 0 0 35px;
   }

   {CustomCSS}
   </style>
   <!--[if IE]>
   <style>
   .post
   {
      height: 1%;
   }
   
   .title span span
   {
      padding-right: 12px;
   }
   </style>
   <![endif]-->
</head>
<body>
<table id="container" cellspacing="0" cellpadding="0">
<tr>
<td id="posts" rowspan="2">
{block:Posts}
   <div class="post">
{block:Text}
      <div class="type"><span><a href="{Permalink}">{lang:Text}</a></span></div>
      <div class="when">{block:Date}{ShortMonth}. {DayOfMonth}, {Year}{/block:Date}</div>
      {block:Title}<h2>{Title}</h2>{/block:Title}
      <div class="content">{Body}</div>
{/block:Text}
{block:Photo}
      <div class="type"><span><a href="{Permalink}">{lang:Photo}</a></span></div>
      <div class="when">{block:Date}{ShortMonth}. {DayOfMonth}, {Year}{/block:Date}</div>
      <div class="image">{LinkOpenTag}<img src="{PhotoURL-500}" alt="{PhotoAlt}"/>{LinkCloseTag}</div>
      {block:Caption}<div class="content">{Caption}</div>{/block:Caption}
{/block:Photo}
{block:Photoset}
      <div class="type"><span><a href="{Permalink}">{lang:Photoset}</a></span></div>
      <div class="when">{block:Date}{ShortMonth}. {DayOfMonth}, {Year}{/block:Date}</div>
      <div class="image">{Photoset-500}</div>
      {block:Caption}<div class="caption">{Caption}</div>{/block:Caption}
{/block:Photoset}
{block:Link}
      <div class="type"><span><a href="{Permalink}">{lang:Link}</a></span></div>
      <div class="when">{block:Date}{ShortMonth}. {DayOfMonth}, {Year}{/block:Date}</div>
      <h2><a href="{URL}" {Target}>{Name}</a></h2>
      {block:Description}<div class="content">{Description}</div>{/block:Description}
{/block:Link}
{block:Chat}
      <div class="type"><span><a href="{Permalink}">{lang:Chat}</a></span></div>
      <div class="when">{block:Date}{ShortMonth}. {DayOfMonth}, {Year}{/block:Date}</div>
      {block:Title}<h2>{Title}</h2>{/block:Title}
      <table class="chat" cellspacing="0" cellpadding="0" border="0">
      {block:Lines}
      <tr><td class="label" nowrap>{block:Label}{Label}:{/block:Label}</td><td class="line">{Line}</td></tr>
      {/block:Lines}
      </table>
{/block:Chat}
{block:Quote}
      <div class="type"><span><a href="{Permalink}">{lang:Quote}</a></span></div>
      <div class="when">{block:Date}{ShortMonth}. {DayOfMonth}, {Year}{/block:Date}</div>
      <div class="quote">{Quote}</div>
      {block:Source}<div class="source">&mdash;&nbsp;{Source}</div>{/block:Source}
{/block:Quote}
{block:Video}
      <div class="type"><span><a href="{Permalink}">{lang:Video}</a></span></div>
      <div class="when">{block:Date}{ShortMonth}. {DayOfMonth}, {Year}{/block:Date}</div>
      <div class="video">{Video-500}</div>
      {block:Caption}<div class="content">{Caption}</div>{/block:Caption}
{/block:Video}
{block:Audio}
      <div class="type"><span><a href="{Permalink}">{lang:Audio}</a></span></div>
      <div class="when">{block:Date}{ShortMonth}. {DayOfMonth}, {Year}{/block:Date}</div>
      <div class="audio">{AudioPlayer}</div>
      <div class="plays">( {lang:Played PlayCount times} )</div>
      {block:Caption}<div class="content">{Caption}</div>{/block:Caption}
{/block:Audio}
{block:Answer}
      <div class="type"><span><a href="{Permalink}">{lang:Answer}</a></span></div>
      <div class="when">{block:Date}{ShortMonth}. {DayOfMonth}, {Year}{/block:Date}</div>
      <div class="content">
      <p>{lang:Asker asked}:</p>
      <blockquote>{Question}</blockquote>
      <p>{lang:Answer}:</p>
      <blockquote>{Answer}</blockquote>
      </div>
{/block:Answer}
   </div>

   {block:PostNotes}
   <div class="post">
      <div class="title"><span style="background-color: {color:PageBack}"><span style="background-color: {color:PageBack}">notes</span></span></div>
      {PostNotes}
   </div>
   {/block:PostNotes}
{/block:Posts}

   <div class="post">
   {block:Pagination}
      <div class="type">{block:NextPage}&nbsp;&nbsp;<span><a href="{NextPage}">{lang:Older}</a></span>&nbsp;&nbsp;{/block:NextPage}&nbsp;{block:PreviousPage}&nbsp;&nbsp;<span><a href="{PreviousPage}">{lang:Newer}</a></span>&nbsp;&nbsp;{/block:PreviousPage}</div>
      <div class="when">{lang: Page CurrentPage of TotalPages}</div>
   {/block:Pagination}
   {block:PermalinkPagination}
      <div class="type">{block:NextPost}&nbsp;&nbsp;<span><a href="{NextPost}">{lang:Older}</a></span>&nbsp;&nbsp;{/block:NextPost}&nbsp;{block:PreviousPost}&nbsp;&nbsp;<span><a href="{PreviousPost}">{lang:Newer}</a></span>&nbsp;&nbsp;{/block:PreviousPost}</div>
      <div class="when">&nbsp;</div>
   {/block:PermalinkPagination}
   {block:DayPagination}
      <div class="type">{block:NextDayPage}&nbsp;&nbsp;<span><a href="{NextDayPage}">{lang:Older}</a></span>&nbsp;&nbsp;{/block:NextDayPage}&nbsp;{block:PreviousDayPage}&nbsp;&nbsp;<span><a href="{PreviousDayPage}">{lang:Newer}</a></span>&nbsp;&nbsp;{/block:PreviousDayPage}</div>
      <div class="when">&nbsp;</div>
   {/block:DayPagination}
   </div>
</td>
<td id="topside">
   <table id="logname" cellspacing="0" cellpadding="0">
   <tr>
      <td id="logname-l">&nbsp;</td>
      <td id="logname-c"><a href="/">{Title}</a></td>
      <td id="logname-r">&nbsp;</td>
   </tr>
   </table>
      <div class="title">Mi vecina Marie Marca y Cuéntalo</br>
      --------
          
      </div>
      <div class="content">{Description}</div>
   </div>
   
   {block:IfShowLinkForRandomPost}<div class="heading">
      <div class="title"><span><a href="/random">{lang:Random}</a></span></div>
   </div>{/block:IfShowLinkForRandomPost}
   {block:AskEnabled}<div class="heading">
      <div class="title"><span><a href="/ask">{AskLabel}</a></span></div>
   </div>{/block:AskEnabled}
   {block:SubmissionsEnabled}<div class="heading">
      <div class="title"><span><a href="/submit">{SubmitLabel}</a></span></div>
   </div>{/block:SubmissionsEnabled}
    <div class="heading">
      
   </div>
   {block:GroupMembers}
   <div class="heading space">
      <div class="title"><span><span>{lang:Members}</span></span></div>
      <div class="tumblrs">
         {block:GroupMember}<a href="{GroupMemberURL}"><img src="{GroupMemberPortraitURL-30}" alt="{GroupMemberTitle}" title="{GroupMemberTitle}" /></a>{/block:GroupMember}
      </div>
   </div>
   {/block:GroupMembers}
   
   {block:IfShowPeopleIFollow}{block:Following}
   <div class="heading space">
      <div class="title"><span><span>{lang:Following}</span></span></div>
      <div class="tumblrs">
         {block:Followed}<a href="{FollowedURL}"><img src="{FollowedPortraitURL-30}" alt="{FollowedTitle}"  title="{FollowedTitle}" /></a>{/block:Followed}
      </div>
   </div>
   {/block:Following}{/block:IfShowPeopleIFollow}
</td>
</tr>
<tr>
<td id="botside">
   <div class="heading">
      <div class="title"><span><span>design</span></span></div>
      <div class="center">
         <a href="http://ninjineer.tumblr.com">Robert Boylan</a>
      </div>
   </div>
   <div class="heading">
      <div class="title"><span><span>platform</span></span></div>
      <div class="center">
         <a href="http://www.tumblr.com">Tumblr</a>
      </div>
   </div>
</td>
</tr>
</table>
</body>
</html>