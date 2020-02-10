# NLS Calculator

Welcome to the nls-calculator wiki! 

## Problem

Microsoft has removed the Calculator application from Windows, and our client wants a way to do basic arithmetic calculations. They would like this to be a desktop or web-based application.

## Solution

Windows executable or single-page app deployed either locally or remotely. Review the Tech Stack Considerations document for further information.

- Decided to use a single-page javascript app (html document) as can be deployed locally in one file and there is an abundance of pre-built applications free for personal and commercial use under their MIT or Apache licence.
- Unit test present
- No installation (Capable of launch through double-click or via web URL: hosted on a static page on a webserver)
- Quick to build (<20 mins)
- Developer friendly - Node Package Manager (NPM) used to build dependencies
- Easily distributed as a single, non-threatening file
- Will work on any legacy browser as uses no special libraries and does not use latest ECMAscript syntaxes

## Notes

Follow readme for installation instructions

