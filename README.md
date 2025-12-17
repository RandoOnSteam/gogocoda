## Introduction 

This is a Japanese LAME (MP3 Encoding library) fork by PEN@海猫 and へるみ. Circa 05/23/2004 (May 23rd 2004), this is version 3.13. GoGoCoda uses its own API interface and is known for being fast as it has most of the repetitive parts of its implementation written in raw NASM assembly.

## What is this repository then?

This repository is that but some tweaks to make it build on modern MSVC (tested with 2019 and 2026). Note the dll project is the only one tested; to make the console version to build you'd need to go into the individual properties of each .nasm file and change "$(Input)" to "%(Filename)" in the output property.

## Building

To build you'll need MSVC 2019, 2022, or 2026 and an older version of NASM back when the executable had a "w" appended to it. I used 0.98.39:

https://sourceforge.net/projects/nasm/files/Win32%20binaries/0.98.39/

This is due to GoGoCoda using some syntax that won't compile on modern NASM (capitol F after floating points and more).

After that make sure your PATH environment variable points to the nasm binaries. Then you are good to build. When the project is open build gogo.dll, which will be put in the bin directory in the root directory.

## Using the API

The main API interface is in gogo.h in the engine directory. The API consists of 10 functions prepended with "MPGE_", with MPGE_getVersion() being reserved for DLLs. Just load the library and check for MPGE_getVersion, then load the other functions and you are good to go.

	'''
	#ifdef GOGO_DLL_EXPORTS
	#	define		EXPORT				__declspec(dllexport) __cdecl	
	#	define		EXPORT_VB			__declspec(dllexport) __stdcall	
	#else
	#	define		EXPORT
	#	define		EXPORT_VB
	#endif
	typedef int MERET;
	typedef	unsigned long			UPARAM;
	MERET	EXPORT	MPGE_initializeWork(void);
	MERET	EXPORT	MPGE_setConfigure(UPARAM mode, UPARAM dwPara1, UPARAM dwPara2);
	MERET	EXPORT	MPGE_getConfigure(UPARAM mode, void *para1);
	MERET	EXPORT	MPGE_detectConfigure(void);
	MERET	EXPORT	MPGE_processFrame(void);
	MERET	EXPORT	MPGE_closeCoder(void);
	MERET	EXPORT	MPGE_endCoder(void);
	MERET	EXPORT	MPGE_getUnitStates( unsigned long *unit );
	MERET	EXPORT	MPGE_processTrack(void);
	MERET	EXPORT	MPGE_getVersion( unsigned long *vercode,  char *verstring );
	'''
	
One thing of note is that in the DLL it will have a second set of functions with "VB" appended to them. These are in the stdcall calling convention and intended for old Visual Basic version 6, which is largely not of note in the modern year.
	
# GoGoCoda homepage

https://www.marinecat.net/free/windows/mct_free.htm

