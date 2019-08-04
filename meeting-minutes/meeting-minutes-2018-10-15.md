# Table of Contents

- [Table of Contents](#table-of-contents)
- [Date/Time](#datetime)
- [Attendees](#attendees)
- [Outstanding Action Items](#outstanding-action-items)
- [Agenda](#agenda)
- [Decisions Made](#decisions-made)
- [Action Items](#action-items)

# Date/Time

2018/10/15

# Attendees

| Name             | Organisation            |
| ---------------- | ----------------------- |
| Leo Papadopoulos | Cloud9 Technologies LLC |
| Zeno Lee         | Cloud9 Technologies LLC |
| Kapil Mohindra   | Cloud9 Technologies LLC |
| Jim Miller       | Cloud9 Technologies LLC |
| Oliver Kemmis    | comitFS                 |
| Tom Schady       | Greenkey Technologies   |
| Mark Erdtmann    | Tradeweb                |
| Justin Peterson  | Tradeweb                |
| Rob Underwood    | FINOS                   |

# Outstanding Action Items

N/A

# Agenda


- **Convene & roll call - Leo Papadopoulos (5 min)**
- **Review WG Links - Leo Papadopoulos - (5 min)**
  
  * WG Home Page with meeting info:
    https://finosfoundation.atlassian.net/wiki/spaces/VOICE/pages/154632282/Call+Metadata+Standardization+Working+Group
  * Mailing Lists:
    * voice@finos.org - Join here: https://groups.google.com/a/finos.org/forum/#!forum voice - this is for all FINOS Voice Program activity.
    * voice-call-metadata-standardization@finos.org - Join here: https://groups.google.com/a/finos.org/forum/#!forum/voice-call-metadata-standardization
  * GitHub: https://github.com/finos-voice/voice-metadata-standard
- **Review Charter - Leo Papadopoulos - (5 min)**
  
    The group will define and agreed upon format for call metadata. This includes call details, voice recordings, and transcribed voice. The goal being that consumers can design to one interface and always be able to consume data from any voice provider.

    **Leo**: Walked the group though the charter and explained the value prop if both vendors/producers and consumers use the same standard.Leo: We are not defining the transport layer; our purpose is the data format (currently being done in JSON)

    **Leo**: No questions on the charter and therefore no changes for now.
- **Review Initial Check-In - Zeno Lee - (5 min)**
  
  * Review present integrations to this standard (NICE, Verint, Redbox, etc)
  * Review what is presently there and how to standardize as broadly as possible. https://github.com/finos-voice/voice-metadata-standard|
- **Review anticipated next standard proposal - Leo Papadopoulos - (5 min)**
  
    **Leo**: Our first standard is what C9 calls the "analytics API". The first standard was for voice recording. 
    Three use cases – the data may be differ
    TWO POST CALL USE CASES:
    Data for the purpose of call logging. Each record include the call recording and all the call records associated with it. ← This is the first check in to GIT shown below by Zeno
    Data for the purpose of call activity. Support putting call records only regardless of recording. ←  A draft will be put  out before the next meeting.
    ONE REALTIME USE CASES:

    Real time call activity. These are not call records per se, but the events of a call sent out in realtime. It is expected that the data format will be similar to the above.

    Zeno introduced himself and the trader API: 


    ![trader API](meeting-minutes/meeting-minutes-2018-10-15-traderapi.png)


    Goal of this group is to make sure everyone is OK with this. 
    **Tom**: Asked a question about a multi-way call (e.g., a conference call, a three way call). 
    **Leo**: The specification will make it clear how multi-way calls are handled.
    **Tom**: As we develop a spec, we need figure out
    **Tom**: What use cases?
    **Tom**: What data types?
    **Tom**: Will we support whispering? 
    **Leo**: Cloud9 to put out a specification that describes fields. Then that will be something we can collaborate on.
- **Agree on method of collaboration on this standard - Leo Papadopoulos - (5 min)**
  
    Brainstorm with the group on how to best collaborate between meetings on this standard.
- **Next steps - Leo Papadopoulos - (5 min)**
  
    See below and above.

# Decisions Made

- [x] Documentation will be in GitHub
- [x] This mailing list will be used for group   communications: voice-call-metadata-standardization@finos.org
- [x] Use GitHub processes (i.e.: pull requests) for collaborating.

# Action Items

- [x] Leo Papadopoulos to assure Cloud9 puts out a draft specification before the next meeting.
- [x] Everyone. Sign up to the WG mailing list: https://groups.google.com/a/finos.org/forum/\#!forum/voice-call-metadata-standardization
- [x] Leo Papadopoulos to research best way to document the proposed JSON format and field definitions