# Considered Tech Stacks

This page will highlight the pros and cons of using the tech stack options

## Native/Desktop only app (C#)
- .Net Core (dependency)
- can build GUI and console apps
- Exceptional compatibility with windows legacy systems, however poor compatibility with *nix systems

## Server-side Script (PHP/Python)
- Requires local/remote server with PHP or compatible version of Python
- If local requires knowledge of executing script with appropriate library
- Deployable once, link to resource for usage

## Client-side Script (JavaScript)
- Requires browser (ECMAscript version syntax will determine legacy browser compatibility)
- Internet access not required
- Can launch with double-click (html page through preferred browser)

## Conclusion
As this project is to satisfy the need on Windows platforms, then the Desktop or single-page JavaScript application would be the most appropriate for the client.

JavaScript offers the fastest solution for deployment as executable applications (eg. exe) will most likely not go through firewalls or be accepted as email attachments. JavaScript also offers the benefit of being deployed on a server as well as run locally without an internet connection.

