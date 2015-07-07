# ODK Voice
**Voice is unsupported.**

It stopped at an early stage of development and has never been officially released.

## Overview
ODK Voice is a system for delivering surveys using automated phone dialogs (IVR). Participants can call or be called by ODK Voice, and answer a series of questions using the phone keypad (DTMF) or by recording audio responses.

ODK Voice is based on [XForms](http://code.javarosa.org/wiki/buildxforms) and is powered by [JavaRosa](http://code.javarosa.org/). Data collected by ODK Voice is automatically aggregated by [ODK Aggregate](https://opendatakit.org/use/aggregate/), or can be hooked up to any backend with XForms support (e.g. OpenMRS). Ideally, this tool would be used to collect data from participants who don't have access to smartphones and specialized data collection software, or low-literacy participants.

## Features
  * Support for most JavaRosa XForms control types:
    * Audio recording
    * Integer
    * String
    * Select1
    * Select
    * Date
    * Info (Read-Only)
  * Multi-Language XForms Support
  * Multiple form support
  * Easy prompt recording over the phone
  * Integration with ODK Aggregate (and easy integration with other XForms backends)
  * Form and prompt management
  * Outgoing call management
  * OpenMRS integration (in development)
  * Speech Recognition (ASR) _not supported_

## Setup Instructions

ODK Voice can be run locally with a computer and GSM modem or through a hosted provider such as [Voxeo](http://www.voxeo.com).

The documentation on how to set up ODK Voice is available under the /doc folder of the ODKVoice server.  See http://htmlpreview.github.com/?https://github.com/opendatakit/voice/blob/master/war/doc/help.html

## Demo

The ODK Voice demo server has been taken down. Please volunteer to set one up for others! The old demo instructions are commented-out in the wiki markup for the next person who wants to set up a demo.

### Having Problems?
Please direct questions to the [mailing list](http://groups.google.com/group/opendatakit).