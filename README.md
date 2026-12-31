# Jini-Print-API
A project to reimplement the Jini Print API

As announced here: https://web-beta.archive.org/web/20060820195312/http://www.jini.org:80/wiki/Main_Page, the Jini specifications, found on the previous page, by following the link https://web-beta.archive.org/web/20060924061445/http://www.jini.org/wiki/Category:Jini_Specifications including the Jini Print Service API Draft Standard Version 1.0 https://web-beta.archive.org/web/20060924072756/http://www.jini.org/files/specs/print-api/index.html was released under the Apache License V2.0.

This project will reimplement and update the standard for IPPv2.x, including support for 3D Printers.

Relevant IPP Standards can be found here: http://www.pwg.org/

## History

This API came before Java's own print API, `javax.print`, not after it.

The Jini Printing Working Group, which included Xerox, developed it from 1999 and published Draft Standard Version 1.0 on 23 May 2000. The working group asked the expert group for [JSR 6, the Unified Printing API](https://jcp.org/en/jsr/detail?id=6), to adopt parts of it for the Java platform. The [JSR 6 overview](https://jcp.org/aboutJava/communityprocess/review/jsr006/jsr06_overview.html) says its draft was very largely derived from the working group's work. The result was `javax.print`.

This project began in 2017 from the Jini specification. It uses the `javax.print` types where they exist, and adds the parts that belong to a network print service: discovery, leases, remote events and jobs made up of several documents.

The [revision history](JiniPrint/src/main/javadoc/net/jini/print/doc-files/revisionhistory.html) lists the changes from 1999 onwards.

## Status and direction

This is a draft API. There is no print service implementation yet.

The intent is to support 3D printing and additive manufacturing as well as printing on paper. The API will be reviewed and updated to current best practice before an implementation is written, so expect it to change.
