Sublime Text3 to build the js file
1. install the node.js
1. write the following settings in the new build settings Tools > Build System > New Build System, name it javascript.sublime-build
{
	"cmd":["killall node;/usr/local/bin/node $file",""],
	"file_regex":"^[ ]*File \"(...*?)\",line([0-9]*)",
	"working_dir":"$(project_path:${folder}}",
		"selector":"source.js",
		"shell":true,
		"encoding":"utf-8",
		"windows":{

			"cmd":["taskkill /f /im node.exe >nul 2>nul &node","$file"]

			},
			"linux":{
				"cmd":["killall node;node","$file"]
			}
}
3.test it

Troubleshooting:
1. if the node command is not found, install the nodejs package
2.close the sublime and try it again