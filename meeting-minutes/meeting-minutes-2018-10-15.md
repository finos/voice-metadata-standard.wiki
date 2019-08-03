# Table of Contents

- [Date/Time](#CMS-WGMeetingMinutes2018-10-15-Date/Time)
- [Attendees](#CMS-WGMeetingMinutes2018-10-15-Attendees)
- [Outstanding Action Items](#CMS-WGMeetingMinutes2018-10-15-OutstandingActionItems)
- [Agenda](#CMS-WGMeetingMinutes2018-10-15-Agenda)
- [Decisions Made](#CMS-WGMeetingMinutes2018-10-15-DecisionsMade)
- [Action Items](#CMS-WGMeetingMinutes2018-10-15-ActionItems)

# Date/Time

2018/10/15

# Attendees

<table>
<colgroup>
<col style="width: 42%" />
<col style="width: 57%" />
</colgroup>
<thead>
<tr class="header">
<th>Name</th>
<th>Organisation</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><div class="content-wrapper">
<p>Leo Papadopoulos</p>
</div></td>
<td>Cloud9 Technologies LLC</td>
</tr>
<tr class="even">
<td><div class="content-wrapper">
<p>Zeno Lee</p>
</div></td>
<td>Cloud9 Technologies LLC</td>
</tr>
<tr class="odd">
<td>Kapil Mohindra</td>
<td>Cloud9 Technologies LLC</td>
</tr>
<tr class="even">
<td>Jim Miller</td>
<td>Cloud9 Technologies LLC</td>
</tr>
<tr class="odd">
<td>Oliver Kemmis</td>
<td>comitFS</td>
</tr>
<tr class="even">
<td>Tom Schady</td>
<td>Greenkey Technologies</td>
</tr>
<tr class="odd">
<td>Mark Erdtmann</td>
<td>Tradeweb</td>
</tr>
<tr class="even">
<td>Justin Peterson</td>
<td>Tradeweb</td>
</tr>
<tr class="odd">
<td>Rob Underwood</td>
<td>FINOS</td>
</tr>
</tbody>
</table>

# Outstanding Action Items

N/A

# Agenda

<table style="width:100%;">
<colgroup>
<col style="width: 4%" />
<col style="width: 21%" />
<col style="width: 10%" />
<col style="width: 62%" />
</colgroup>
<thead>
<tr class="header">
<th>Time</th>
<th>Item</th>
<th>Who</th>
<th>Notes from the Meeting</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>5 min</td>
<td>Convene &amp; roll call</td>
<td><div class="content-wrapper">
<p>Leo Papadopoulos</p>
</div></td>
<td><br />
</td>
</tr>
<tr class="even">
<td>5 min</td>
<td>Review WG Links</td>
<td>Leo Papadopoulos</td>
<td><p>WG Home Page with meeting info:</p>
<p>- <a href="https://finosfoundation.atlassian.net/wiki/spaces/VOICE/pages/154632282/Call+Metadata+Standardization+Working+Group" class="x_OWAAutoLink">https://finosfoundation.atlassian.net/wiki/spaces/VOICE/pages/154632282/Call+Metadata+Standardization+Working+Group</a></p>
<p>Mailing Lists:</p>
<p>- <a href="mailto:voice@finos.org">voice@finos.org</a> - Join here: <a href="https://groups.google.com/a/finos.org/forum/#!forum/voice">https://groups.google.com/a/finos.org/forum/#!forum/voice</a> - this is for all FINOS Voice Program activity.</p>
<p>- voice-call-metadata-standardization@finos.org - Join here: https://groups.google.com/a/finos.org/forum/#!forum/voice-call-metadata-standardization</p>
<p>GitHub: <a href="https://github.com/finos-voice/voice-metadata-standard">https://github.com/finos-voice/voice-metadata-standard</a></p></td>
</tr>
<tr class="odd">
<td>5 min</td>
<td>Review Charter</td>
<td>Leo Papadopoulos</td>
<td><p><em>The group will define and agreed upon format for call metadata. This includes call details, voice recordings, and transcribed voice. The goal being that consumers can design to one interface and always be able to consume data from any voice provider.</em></p>
<p>Leo: Walked the group though the charter and explained the value prop if both vendors/producers and consumers use the same standard.Leo: We are not defining the transport layer; our purpose is the data format (currently being done in JSON)</p>
<p>Leo: No questions on the charter and therefore no changes for now.</p></td>
</tr>
<tr class="even">
<td>5 min</td>
<td>Review Initial Check-In</td>
<td>Zeno Lee</td>
<td><p>- Review present integrations to this standard (NICE, Verint, Redbox, etc)</p>
<p>- Review what is presently there and how to standardize as broadly as possible. <a href="https://github.com/finos-voice/voice-metadata-standard">https://github.com/finos-voice/voice-metadata-standard</a></p></td>
</tr>
<tr class="odd">
<td>5 min</td>
<td>Review anticipated next standard proposal</td>
<td>Leo Papadopoulos</td>
<td><div class="content-wrapper">
<p>Leo: Our first standard is what C9 calls the "analytics API". The first standard was for voice recording. </p>
<p>Three use cases – the data may be differ</p>
<p><span class="underline"><strong>TWO</strong></span> POST CALL USE CASES:</p>
<p>Data for the purpose of call logging. Each record include the call recording and all the call records associated with it. ← This is the first check in to GIT shown below by Zeno</p>
<p>Data for the purpose of call activity. Support putting call records only regardless of recording. ←  A draft will be put  out before the next meeting.</p>
<p><span class="underline"><strong>ONE</strong></span> REALTIME USE CASES:</p>
<ul>
<li>Real time call activity. These are not call records per se, but the events of a call sent out in realtime. It is expected that the data format will be similar to the above.</li>
</ul>
<p>Zeno introduced himself and the trader API: <br />
<br />
<img src="attachments/571768911/584646696.png?height=250" height="250" /></p>
<p><br />
</p>
</div>
<p>Goal of this group is to make sure everyone is OK with this. </p>
<p>Tom: Asked a question about a multi-way call (e.g., a conference call, a three way call). </p>
<p>Leo: The specification will make it clear how multi-way calls are handled.</p>
<p>Tom: As we develop a spec, we need figure out</p>
<p>Tom: What use cases?</p>
<p>Tom: What data types?</p>
<p>Tom: Will we support whispering? </p>
<p>Leo: Cloud9 to put out a specification that describes fields. Then that will be something we can collaborate on.</p>
<p><br />
</p></td>
</tr>
<tr class="even">
<td>5 min</td>
<td>Agree on method of collaboration on this standard</td>
<td><div class="content-wrapper">
<p>Leo Papadopoulos</p>
</div></td>
<td>Brainstorm with the group on how to best collaborate between meetings on this standard.</td>
</tr>
<tr class="odd">
<td>5 min</td>
<td>Next steps</td>
<td>Leo Papadopoulos</td>
<td>See below and above.</td>
</tr>
</tbody>
</table>

# Decisions Made

- Documentation will be in GitHub
- This mailing list will be used for group
  communications: voice-call-metadata-standardization@finos.org
- Use GitHub processes (i.e.: pull requests) for collaborating.

# Action Items

- Leo Papadopoulos to assure Cloud9 puts out a draft specification before the next meeting.
- Everyone. Sign up to the WG mailing list: https://groups.google.com/a/finos.org/forum/\#!forum/voice-call-metadata-standardization
- Leo Papadopoulos to research best way to document the proposed JSON format and field definitions