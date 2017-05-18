# Installing applets on a javacard using osx

probably similar on linux

Reader used: REINER SCT cyberJack RFID standard

Javacard used: NXP JCOP J3D (ATR 3B 89 80 01 4A 43 4F 50 32 34 32 52 32 4A)

## test system

	$ uname -v
	Darwin Kernel Version 16.4.0: Thu Dec 22 22:53:21 PST 2016; root:xnu-3789.41.3~3/RELEASE_X86_64
	$ java -version
	java version "1.8.0_102"
	Java(TM) SE Runtime Environment (build 1.8.0_102-b14)
	Java HotSpot(TM) 64-Bit Server VM (build 25.102-b14, mixed mode)
	$ export JAVA_HOME=$(/usr/libexec/java_home)

## Build terminal application

	$ wget -q https://www.cs.ru.nl/E.Poll/hw/samples/CalcTerminalSmartCardIO.zip
	$ unzip -q CalcTerminalSmartCardIO.zip CalcTerminal/src/terminal/CalcTerminal.java
	$ javac CalcTerminal/src/terminal/CalcTerminal.java
	$ java -cp CalcTerminal/src terminal.CalcTerminal
	Card does not contain CalcApplet?!

## Build Applet

	$ wget -q https://www.cs.ru.nl/E.Poll/hw/samples/CalcApplet.zip
	$ unzip -q CalcApplet.zip CalcApplet/src/applet/CalcApplet.java
	$ wget -q https://github.com/martinpaljak/oracle_javacard_sdks/archive/master.zip
	$ unzip -q master.zip
	$ javac -source 1.3 -target 1.1 -cp oracle_javacard_sdks-master/jc221_kit/lib/api.jar CalcApplet/src/applet/CalcApplet.java 
	warning: [options] bootstrap class path not set in conjunction with -source 1.3
	warning: [options] source value 1.3 is obsolete and will be removed in a future release
	warning: [options] target value 1.1 is obsolete and will be removed in a future release
	warning: [options] To suppress warnings about obsolete options, use -Xlint:-options.
	4 warnings
	$ grep CALC_APPLET_AID CalcTerminal/src/terminal/CalcTerminal.java -A1
    	static final byte[] CALC_APPLET_AID = { (byte) 0x3B, (byte) 0x29,
            	(byte) 0x63, (byte) 0x61, (byte) 0x6C, (byte) 0x63, (byte) 0x01 };
	--
    			(byte) 0x00, (byte) 0xA4, (byte) 0x04, (byte) 0x00, CALC_APPLET_AID);
	$ oracle_javacard_sdks-master/jc221_kit/bin/converter -v -out CAP -exportpath oracle_javacard_sdks-master/jc221_kit/api_export_files -classdir CalcApplet/src -applet 0x3B:0x29:0x63:0x61:0x6C:0x63:0x01 applet.CalcApplet applet 0x3B:0x29:0x63:0x61:0x6C 1.0
	
	Java Card 2.2.1 Class File Converter, Version 1.3
	Copyright 2003 Sun Microsystems, Inc. All rights reserved. Use is subject to license terms.
	
	parsing /private/tmp/c/CalcApplet/src/applet/CalcApplet.class
	converting applet.CalcApplet
	parsing /private/tmp/c/oracle_javacard_sdks-master/jc221_kit/api_export_files/javacard/framework/javacard/framework.exp
	parsing /private/tmp/c/oracle_javacard_sdks-master/jc221_kit/api_export_files/java/lang/javacard/lang.exp
	writing /private/tmp/c/CalcApplet/src/applet/javacard/applet.jca
	
	conversion completed with 0 errors and 0 warnings.

## Install

	$ wget -q https://github.com/martinpaljak/GlobalPlatformPro/releases/download/v0.3.9/gp.jar
	$ java -jar gp.jar -l
	[main] WARN pro.javacard.gp.GlobalPlatform - Unknown/unhandled tag in FCI proprietary data: 9F6E06479120813B00
	[main] WARN pro.javacard.gp.GlobalPlatform - GET STATUS failed for 80F24002024F0000 with 6a88
	# Mode: GP22
	ISD: A000000151000000 (OP_READY)
	     Privs:   SecurityDomain, CardLock, CardTerminate, CardReset, CVMManagement
	
	PKG: A0000001515350 (LOADED)
	     Applet:  A000000151535041
	
	$ java -jar gp.jar -install CalcApplet/src/applet/javacard/applet.cap
	[main] WARN pro.javacard.gp.GlobalPlatform - Unknown/unhandled tag in FCI proprietary data: 9F6E06479120813B00
	[main] WARN pro.javacard.gp.GlobalPlatform - GET STATUS failed for 80F24002024F0000 with 6a88
	CAP loaded
	[main] WARN pro.javacard.gp.GlobalPlatform - GET STATUS failed for 80F24002024F0000 with 6a88
	$ java -jar gp.jar -l
	[main] WARN pro.javacard.gp.GlobalPlatform - Unknown/unhandled tag in FCI proprietary data: 9F6E06479120813B00
	# Mode: GP22
	ISD: A000000151000000 (OP_READY)
	     Privs:   SecurityDomain, CardLock, CardTerminate, CardReset, CVMManagement
	
	APP: 3B2963616C6301 (SELECTABLE)
	
	PKG: A0000001515350 (LOADED)
	     Applet:  A000000151535041
	
	PKG: 3B2963616C (LOADED)
	     Applet:  3B2963616C6301
	
	$ java -cp CalcTerminal/src terminal.CalcTerminal

## Delete

	$ java -jar gp.jar -delete 3B2963616C
	[main] WARN pro.javacard.gp.GlobalPlatform - Unknown/unhandled tag in FCI proprietary data: 9F6E06479120813B00