using [BouncingDVDLogoReactSVG](https://github.com/andrewchmr/BouncingDVDLogoReactSVG)

[dvdlogo_v2.zip](https://github.com/andythebreaker/andythebreaker/files/15046857/dvdlogo_v2.zip)

https://github.com/andythebreaker/andythebreaker/assets/43373581/68a3ca77-18d4-409d-9f0c-10d4342e947b

```python=
import re

# Open the input file for reading
with open('input.txt', 'r') as file:
    # Read the content of the file
    content = file.read()

# Define the regular expression pattern for extracting URLs
pattern = r'(https?://[^\s\)]+)'

# Find all URLs in the content using the regular expression
urls = re.findall(pattern, content)

# Open the output file for writing
with open('output.txt', 'w') as output_file:
    # Write each URL in the specified format to the output file
    svgWidth="{svgWidth}"
    svgHeight="{svgHeight}"
    for url in urls:
        output_file.write(f'<DVDLogo width={svgWidth} height={svgHeight} imgURL="{url}"/>\n')
```

![verilog](https://img.shields.io/badge/-Verilog-0d1117?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyBpZD0ibG9nb3NhbmR0eXBlc19jb20iIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyIgdmlld0JveD0iMCAwIDE1MCAxNTAiPjxzdHlsZT4uc3Qxe2ZpbGw6I2IzMWUzYn0uc3Qye2ZpbGw6I2VlM2EyNX08L3N0eWxlPjxwYXRoIGQ9Ik0wIDBoMTUwdjE1MEgwVjB6IiBmaWxsPSJub25lIiBpZD0iTGF5ZXJfMyIvPjxnIGlkPSJ4aWxpbngiPjxwYXRoIGNsYXNzPSJzdDEiIGQ9Ik01NC4zIDEwMi45bDI0LjYtMjguMS0yNC42LTI4LjEgMjQuNi0yOC40SDQyLjdMMTguMSA0Ni43bDI0LjYgMjguMS0yNC42IDI4LjFMNDIuNyAxMzFoMzYuMnpNMTI3LjcgMTguM0g3OC45bDI0LjIgMjguNHpNNzguOSAxMzEuNGg0OC44bC0yNC42LTI4LjV6Ii8+PHBhdGggY2xhc3M9InN0MiIgZD0iTTE4LjEgNDYuN2wyNC42LTI4LjRoMzYuMkw1NC4zIDQ2Ljd6TTE4LjEgMTAyLjlsMjQuNi0yOC4xaDM2LjJsLTI0LjYgMjguMXpNMTI3LjcgMTguM0g3OC45bDI0LjIgMjguNHoiLz48L2c+PC9zdmc+)&nbsp;
![raspberrypi](https://img.shields.io/badge/-Embedded%20Systems-0d1117?style=flat-square&logo=raspberrypi)&nbsp;
![arduino](https://img.shields.io/badge/-arduino-0d1117?style=flat-square&logo=arduino)&nbsp;
![matlab](https://img.shields.io/badge/-matlab-0d1117?style=flat-square&logo=data:image/svg%2bxml;base64,PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0idXRmLTgiPz48IS0tIFVwbG9hZGVkIHRvOiBTVkcgUmVwbywgd3d3LnN2Z3JlcG8uY29tLCBHZW5lcmF0b3I6IFNWRyBSZXBvIE1peGVyIFRvb2xzIC0tPgo8c3ZnIHdpZHRoPSI4MDBweCIgaGVpZ2h0PSI4MDBweCIgdmlld0JveD0iMCAwIDMyIDMyIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHhtbG5zOnhsaW5rPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hsaW5rIj48ZGVmcz48bGluZWFyR3JhZGllbnQgaWQ9ImEiIHgxPSIxNi44MDMiIHkxPSIxNi42MzEiIHgyPSIxNS4wMTMiIHkyPSIyMi40MTEiIGdyYWRpZW50VHJhbnNmb3JtPSJtYXRyaXgoMSwgMCwgMCwgLTEsIDAsIDMyKSIgZ3JhZGllbnRVbml0cz0idXNlclNwYWNlT25Vc2UiPjxzdG9wIG9mZnNldD0iMCIgc3RvcC1jb2xvcj0iIzUxMiIvPjxzdG9wIG9mZnNldD0iMC4yMyIgc3RvcC1jb2xvcj0iIzUyMyIvPjxzdG9wIG9mZnNldD0iMC4zNiIgc3RvcC1jb2xvcj0iIzUzNCIvPjxzdG9wIG9mZnNldD0iMC41MSIgc3RvcC1jb2xvcj0iIzY0NSIvPjxzdG9wIG9mZnNldD0iMC42NiIgc3RvcC1jb2xvcj0iIzU2OCIvPjxzdG9wIG9mZnNldD0iMC44NCIgc3RvcC1jb2xvcj0iIzI5ZCIvPjwvbGluZWFyR3JhZGllbnQ+PGxpbmVhckdyYWRpZW50IGlkPSJiIiB4MT0iMjkuNzEiIHkxPSIxOC45ODMiIHgyPSIxMS43MSIgeTI9IjE0LjU2MyIgZ3JhZGllbnRVbml0cz0idXNlclNwYWNlT25Vc2UiPjxzdG9wIG9mZnNldD0iMC4wODEiIHN0b3AtY29sb3I9IiNjMzMiLz48c3RvcCBvZmZzZXQ9IjAuMTg5IiBzdG9wLWNvbG9yPSIjZGU1MjM5Ii8+PHN0b3Agb2Zmc2V0PSIwLjMxMyIgc3RvcC1jb2xvcj0iI2YwNmUzZSIvPjxzdG9wIG9mZnNldD0iMC40MjEiIHN0b3AtY29sb3I9IiNmYTgwNDIiLz48c3RvcCBvZmZzZXQ9IjAuNSIgc3RvcC1jb2xvcj0iI2ZlODY0MyIvPjxzdG9wIG9mZnNldD0iMC41OCIgc3RvcC1jb2xvcj0iI2ZhN2Y0MiIvPjxzdG9wIG9mZnNldD0iMC42OTYiIHN0b3AtY29sb3I9IiNlZjZjM2UiLz48c3RvcCBvZmZzZXQ9IjAuODMzIiBzdG9wLWNvbG9yPSIjZGM0YzM3Ii8+PHN0b3Agb2Zmc2V0PSIwLjkxNiIgc3RvcC1jb2xvcj0iI2NmMzYzMyIvPjwvbGluZWFyR3JhZGllbnQ+PC9kZWZzPjx0aXRsZT5maWxlX3R5cGVfbWF0bGFiPC90aXRsZT48cGF0aCBkPSJNMiwxNy41NWw3Ljk3LTMuMjJhMjAuNywyMC43LDAsMCwxLDIuNzItMi45NWMuNjYtLjM1LDEuOS0uMTYsNC4xNy0yLjk4LDIuMi0yLjc1LDIuOS01LjEsMy45My01LjEsMS42MywwLDIuODMsMy41Miw0LjY1LDguODVBMTE1LjYyOSwxMTUuNjI5LDAsMCwwLDMwLDI0LjEyYy0xLjktMS43Ny0zLjUyLTMuNjgtNS4zNy0zLjYzLTEuNzIuMDQtMy42MywyLjA4LTUuNzIsNC43LTEuNjYsMi4xLTMuODYsMy41NC00LjcyLDMuNTEsMCwwLTIuMjItNi4yOC00LjA4LTcuM2EyLjY0MSwyLjY0MSwwLDAsMC0yLjM5LjJMMiwxNy41NFoiIHN0eWxlPSJmaWxsOiM0OWQiLz48cGF0aCBkPSJNMTkuOCw0LjAyYy0uNjcuOS0xLjQ4LDIuNTUtMi45NCw0LjM4LTIuMjcsMi44Mi0zLjUsMi42My00LjE3LDIuOThhMTkuNjc0LDE5LjY3NCwwLDAsMC0yLjcyLDIuOTVsMy4zLDIuNDFjMi44LTMuODIsNC4zLTcuOTYsNS40Ny0xMC42NEExMy41NzksMTMuNTc5LDAsMCwxLDE5LjgsNC4wMloiIHN0eWxlPSJmaWxsOnVybCgjYSkiLz48cGF0aCBkPSJNMjAuOCwzLjNjLTIuMTgsMC0zLjY3LDExLjQ4LTExLjcyLDE3Ljg5LDIuMjYtLjM3LDQuMjIsNS4yNCw1LjEyLDcuNTEsNC0uNjgsNy4yLTguMzMsMTAuNDMtOC4yMSwxLjg1LjA3LDMuNDcsMS44Niw1LjM3LDMuNjNDMjUuNjYsMTUsMjMuNjMsMy4zLDIwLjgsMy4zWiIgc3R5bGU9ImZpbGw6dXJsKCNiKSIvPjwvc3ZnPg==)&nbsp;
![html5](https://img.shields.io/badge/-html-0d1117?style=flat-square&logo=html5)&nbsp;
![css3](https://img.shields.io/badge/-css-0d1117?style=flat-square&logo=css3)&nbsp;
![electron](https://img.shields.io/badge/-Electron-0d1117?style=flat-square&logo=electron)&nbsp;
![express](https://img.shields.io/badge/-Express-0d1117?style=flat-square&logo=express)&nbsp;
![nodedotjs](https://img.shields.io/badge/-node.js-0d1117?style=flat-square&logo=nodedotjs)&nbsp;
![npm](https://img.shields.io/badge/-npm-0d1117?style=flat-square&logo=npm)&nbsp;
![pug](https://img.shields.io/badge/-Pug-0d1117?style=flat-square&logo=pug)&nbsp;
![puppeteer](https://img.shields.io/badge/-Puppeteer-0d1117?style=flat-square&logo=puppeteer)&nbsp;
![react](https://img.shields.io/badge/-React-0d1117?style=flat-square&logo=react)&nbsp;
![androidstudio](https://img.shields.io/badge/-Android%20Studio-0d1117?style=flat-square&logo=androidstudio)&nbsp;
![vim](https://img.shields.io/badge/-Vim-0d1117?style=flat-square&logo=vim)&nbsp;
![Linux](https://img.shields.io/badge/-Linux-0d1117?style=flat-square&logo=linuxserver)&nbsp;
![Bash](https://img.shields.io/badge/-Bash-0d1117?style=flat-square&logo=gnubash)&nbsp;
![Docker](https://img.shields.io/badge/-Docker-0d1117?style=flat-square&logo=docker)&nbsp;
![Python](https://img.shields.io/badge/-Python-0d1117?style=flat-square&logo=python)&nbsp;
![C sharp](https://img.shields.io/badge/-C%20Sharp-0d1117?style=flat-square&logo=csharp)&nbsp;
![C](https://img.shields.io/badge/-C-0d1117?style=flat-square&logo=C)&nbsp;
![C++](https://img.shields.io/badge/-C++-0d1117?style=flat-square&logo=C%2B%2B)&nbsp;
![MATLAB](https://img.shields.io/badge/-JavaScript-0d1117?style=flat-square&logo=javascript)&nbsp;
![Java](https://img.shields.io/badge/-Java-0d1117?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI2NCIgaGVpZ2h0PSI2NCIgdmlld0JveD0iMCAwIDMyIDMyIj48cGF0aCBkPSJNMTEuNjIyIDI0Ljc0cy0xLjIzLjc0OC44NTUuOTYyYzIuNTEuMzIgMy44NDcuMjY3IDYuNjI1LS4yNjdhMTAuMDIgMTAuMDIgMCAwIDAgMS43NjMuODU1Yy02LjI1IDIuNjcyLTE0LjE2LS4xNi05LjI0NC0xLjU1em0tLjgtMy40NzNzLTEuMzM2IDEuMDE1Ljc0OCAxLjIzYzIuNzI1LjI2NyA0Ljg2Mi4zMiA4LjU1LS40MjdhMy4yNiAzLjI2IDAgMCAwIDEuMjgyLjgwMWMtNy41MzQgMi4yNDQtMTUuOTc2LjIxNC0xMC41OC0xLjYwM3ptMTQuNzQ3IDYuMDlzLjkwOC43NDgtMS4wMTUgMS4zMzZjLTMuNTggMS4wNy0xNS4wMTQgMS4zOS0xOC4yMiAwLTEuMTIyLS40OCAxLjAxNS0xLjE3NSAxLjctMS4yODIuNjk1LS4xNiAxLjA3LS4xNiAxLjA3LS4xNi0xLjIzLS44NTUtOC4xNzUgMS43NjMtMy41MjYgMi41MSAxMi43NyAyLjA4NCAyMy4yOTYtLjkwOCAxOS45ODMtMi40MDR6TTEyLjIgMTcuNjMzcy01LjgyNCAxLjM5LTIuMDg0IDEuODdjMS42MDMuMjE0IDQuNzU1LjE2IDcuNjk0LS4wNTMgMi40MDQtLjIxNCA0LjgxLS42NCA0LjgxLS42NHMtLjg1NS4zNzQtMS40NDMuNzQ4Yy01LjkzIDEuNTUtMTcuMzEyLjg1NS0xNC4wNTItLjc0OCAyLjc3OC0xLjMzNiA1LjA3Ni0xLjE3NSA1LjA3Ni0xLjE3NXptMTAuNDIgNS44MjRjNS45ODQtMy4xIDMuMjA2LTYuMDkgMS4yODItNS43MTctLjQ4LjEwNy0uNjk1LjIxNC0uNjk1LjIxNHMuMTYtLjMyLjUzNC0uNDI3YzMuNzk0LTEuMzM2IDYuNzg2IDQuMDA3LTEuMjMgNi4wOSAwIDAgLjA1My0uMDUzLjEwNy0uMTZ6bS05LjgzIDguNDQyYzUuNzcuMzc0IDE0LjU4Ny0uMjE0IDE0LjgtMi45NCAwIDAtLjQyNyAxLjA3LTQuNzU1IDEuODctNC45MTYuOTA4LTExLjAwNy44LTE0LjU4Ny4yMTQgMCAwIC43NDguNjQgNC41NDIuODU1eiIgZmlsbD0iIzRlNzg5NiIvPjxwYXRoIGQ9Ik0xOC45OTYuMDAxczMuMzEzIDMuMzY2LTMuMTUyIDguNDQyYy01LjE4MyA0LjExNC0xLjE3NSA2LjQ2NSAwIDkuMTM3LTMuMDQ2LTIuNzI1LTUuMjM2LTUuMTMtMy43NC03LjM3M0MxNC4yOTQgNi44OTMgMjAuMzMyIDUuMyAxOC45OTYuMDAxem0tMS43IDE1LjMzNWMxLjU1IDEuNzYzLS40MjcgMy4zNjYtLjQyNyAzLjM2NnMzLjk1NC0yLjAzIDIuMTM3LTQuNTQyYy0xLjY1Ni0yLjQwNC0yLjk0LTMuNTggNC4wMDctNy41ODcgMCAwLTEwLjk1MyAyLjcyNS01LjcxNyA4Ljc2M3oiIGZpbGw9IiNmNTgyMTkiLz48L3N2Zz4=)&nbsp;
![Pytorch](https://img.shields.io/badge/-Pytorch-0d1117?style=flat-square&logo=Pytorch)&nbsp;
![opencv](https://img.shields.io/badge/-OpenCV-0d1117?&style=flat-square&logo=opencv)&nbsp;
![Mongodb](https://img.shields.io/badge/-Mongodb-0d1117?&style=flat-square&logo=Mongodb)&nbsp;
![Git](https://img.shields.io/badge/-Git-0d1117?style=flat-square&logo=git)&nbsp;
![Visual Studio Code](https://img.shields.io/badge/-Visual%20Studio%20Code-0d1117?style=flat-square&logo=visual-studio-code)&nbsp;