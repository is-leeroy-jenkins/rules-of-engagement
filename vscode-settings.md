# VS Code 


## Settings

```json

{
    "telemetry.telemetryLevel": "off",
    "dotnet.dotnetPath": "C:\\Program Files\\dotnet\\",
    "workbench.preferredDarkColorTheme": "Blackboard",
    "workbench.sideBar.location": "right",
    "dotnetAcquisitionExtension.existingDotnetPath": [
        {
            "extensionId": "ms-dotnettools.csharp",
            "path": "C:\\Users\\teppler\\.dotnet\\dotnet.exe"
        }
    ],
    "security.workspace.trust.untrustedFiles": "open",
    "dotnetAcquisitionExtension.enableTelemetry": false,
    "dotnet.enableTelemetry": false,
    "jupyter.enableExtendedKernelCompletions": true,
    "python.defaultInterpreterPath": "",
    "git.openRepositoryInParentFolders": "never",

    // csharp settings
    "csharp.showOmnisharpLogOnError": true,
    "csharp.debug.justMyCode": true,
    "csharp.debug.enableStepFiltering": true,
    "csharp.debug.symbolOptions.moduleFilter.mode": "loadAllButExcluded",
    "csharp.format.enable": true,
    "csharp.inlayHints.enableInlayHintsForTypes": true,
    "csharp.semanticHighlighting.enabled": true,
    "csharp.suppressDotnetInstallWarning": true,

    // cs-script settings
    "cs-script.fallback_to_launch_json": false,
    "cs-script.enable_code_formatting": true,
    "cs-script.suppress_script_debug_for_workspaces": false,
    "cs-script.decorate_file_links_in_output": true,
    // code runner settings
    "code-runner.clearPreviousOutput": true,
    "code-runner.defaultLanguage": "csharp",
    "code-runner.enableAppInsights": false,
    "code-runner.fileDirectoryAsCwd": true,
    "code-runner.runInTerminal": true,
    "code-runner.showExecutionMessage": true,
    "code-runner.saveAllFilesBeforeRun": false,
    "code-runner.showRunCommandInEditorContextMenu": true,
    "code-runner.showRunCommandInExplorerContextMenu": true,
    "code-runner.saveFileBeforeRun": false,
    "code-runner.executorMap": 
    {
    
        "javascript": "node",
        "java": "cd $dir && javac $fileName && java $fileNameWithoutExt",
        "c": "cd $dir && gcc $fileName -o $fileNameWithoutExt && $dir$fileNameWithoutExt",
        "cpp": "cd $dir && g++ $fileName -o $fileNameWithoutExt && $dir$fileNameWithoutExt",
        "objective-c": "cd $dir && gcc -framework Cocoa $fileName -o $fileNameWithoutExt && $dir$fileNameWithoutExt",
        "php": "php",
        "python": "python -u",
        "perl": "perl",
        "perl6": "perl6",
        "ruby": "ruby",
        "go": "go run",
        "lua": "lua",
        "groovy": "groovy",
        "powershell": "powershell -ExecutionPolicy ByPass -File",
        "bat": "cmd /c",
        "shellscript": "bash",
        "fsharp": "fsi",
        "csharp": "scriptcs",
        "vbscript": "cscript //Nologo",
        "typescript": "ts-node",
        "coffeescript": "coffee",
        "scala": "scala",
        "swift": "swift",
        "julia": "julia",
        "crystal": "crystal",
        "ocaml": "ocaml",
        "r": "Rscript",
        "applescript": "osascript",
        "clojure": "lein exec",
        "haxe": "haxe --cwd $dirWithoutTrailingSlash --run $fileNameWithoutExt",
        "rust": "cd $dir && rustc $fileName && $dir$fileNameWithoutExt",
        "racket": "racket",
        "scheme": "csi -script",
        "ahk": "autohotkey",
        "autoit": "autoit3",
        "dart": "dart",
        "pascal": "cd $dir && fpc $fileName && $dir$fileNameWithoutExt",
        "d": "cd $dir && dmd $fileName && $dir$fileNameWithoutExt",
        "haskell": "runhaskell",
        "nim": "nim compile --verbosity:0 --hints:off --run",
        "lisp": "sbcl --script",
        "kit": "kitc --run",
        "v": "v run",
        "sass": "sass --style expanded",
        "scss": "scss --style expanded",
        "less": "cd $dir && lessc $fileName $fileNameWithoutExt.css",
    },
    
    // python data science settings
    "python.pipenvPath": "C:\\Users\\teppler\\source\\compilers\\py\\python\\Scripts\\pip.exe",
    "python.venvPath": "C:\\Users\\teppler\\source\\compilers\\py\\python\\Scripts",
    "python.languageServer": "Default",
    "python.analysis.inlayHints.callArgumentNames": "all",
    "python.analysis.inlayHints.functionReturnTypes": true,
    "pylint.interpreter": [
        "C:\\Users\\teppler\\source\\compilers\\py\\python\\Scripts\\pylint.exe"
    ],
    "python.condaPath": "C:\\Users\\teppler\\miniconda3\\_conda.exe",
    "C_Cpp.default.compilerPath": "C:\\Users\\teppler\\source\\compilers\\c\\MinGW\\mingw64\\bin\\c++.exe",

    // editor settings
    "editor.fontFamily": "'Source Code Pro', 'Hack', 'Roboto', monospace",
    "editor.fontSize": 12,
    "editor.wordWrapColumn": 100,
    "editor.minimap.scale": 1,
    "editor.minimap.renderCharacters": true,
    "editor.formatOnType": true,
    "editor.parameterHints.cycle": true,
    "editor.tabCompletion": "on",
    "editor.foldingStrategy": "indentation",
    "editor.semanticHighlighting.enabled": true,
    "editor.suggestSelection": "first",
    "editor.autoSurround": "brackets",
    "editor.hover.delay": 500,
    "editor.wordWrap": "wordWrapColumn",
    "editor.defaultFormatter": "vscode.configuration-editing",
    "editor.minimap.size": "fit",

    // workbench settings
    "workbench.enableExperiments": false,
    "workbench.editor.enablePreview": false,
    "workbench.startupEditor": "none",
    "workbench.tree.renderIndentGuides": "always",
    "workbench.view.alwaysShowHeaderActions": true,
    "workbench.editor.highlightModifiedTabs": true,
    "workbench.settings.editor": "json",
    "workbench.commandPalette.history": 100,
    "workbench.preferredHighContrastColorTheme": "Blackboard",

    // update settings
    "update.enableWindowsBackgroundUpdates": false,
    "update.mode": "none",
    "update.showReleaseNotes": false,
    "references.preferredLocation": "view",

    // mssql settings
    "mssql.format.keywordCasing": "uppercase",
    "mssql.format.placeCommasBeforeNextStatement": true,
    "mssql.format.placeSelectStatementReferencesOnNewLine": true,

    // sqlite settings
    "sqlite.sqlite3": "sqlite3",
    "sqlite.recordsPerPage": 300,
    "sqlite.databaseExtensions": [
        "db",
        "db3",
        "sdb",
        "s3db",
        "sqlite",
        "sqlite3"
    ],
    

    // extension settings
    "extensions.autoCheckUpdates": true,
    "explorer.confirmDragAndDrop": false,
    "vsintellicode.modify.editor.suggestSelection": "automaticallyOverrodeDefaultValue",
    "csv-preview.lineNumbers": "source",
    "files.autoSave": "afterDelay",

    // workbench customization settings
    "workbench.colorCustomizations": {
    "button.foreground": "#ffffff",
    "button.hoverBackground": "#104ca7",
    "dropdown.foreground": "#ffffff",
    "dropdown.border": "#2d79db",
    "dropdown.listBackground": "#141313",
    "editorLineNumber.activeForeground": "#ffffff",
    "editor.codeLens": true,
    "editor.selectionBackground": "#302e2e",
    "editor.selectionForeground": "#ffffff",
    "editor.foreground": "#e4dede",
    "errorForeground": "#ff0000",
    "editorPane.background": "#444343",
    "editorBracketMatch.background": "#2c2c01",
    "editor.foldBackground": "#2b2a2a",
    "editor.lineHighlightBackground": "#1a1a1a",
    "editorLineNumber.foreground": "#076b39",
    "editor.background": "#050505",
    "editorWarning.foreground": "#fbff00",
    "editorHint.border": "#fbff00",
    "editorHint.foreground": "#ffffff",
    "editorHoverWidget.background": "#002e0c",
    "editorHoverWidget.border": "#009c27",
    "editorHoverWidget.foreground": "#ffffff",
    "editor.hoverHighlightBackground": "#002e0c",
    "editor.fontLigatures": true,
    "foreground": "#f3f0f0d8",
    "menu.border": "#2d79db",
    "menu.foreground": "#d1cacaef",
    "menu.background": "#202020",
    "menu.separatorBackground": "#503c01",
    "menu.selectionForeground": "#ffffff",
    "menu.selectionBackground": "#503c01",
    "menubar.selectionBorder": "#ffffff",
    "menubar.selectionForeground": "#ffffff",
    "panelTitle.activeBorder": "#1292db",
    "panelSectionHeader.border": "#1292db",
    "breadcrumb.background": "#313131",
    "button.background": "#3b3939",
    "activityBar.activeBorder": "#241700",
    "contrastBorder": "#012569",
    "checkbox.background": "#000000",
    "checkbox.foreground": "#61ff41d8",
    "checkbox.border": "#1292db",
    "imagePreview.border": "#2d79db",
    "panelTitle.activeForeground": "#ffffff",
    "panelInput.border": "#fac106d8",
    "panelTitle.inactiveForeground": "#161616",
    "panelSectionHeader.background": "#777005",
    "panel.border": "#777005",
    "panel.background": "#0c0c0c",
    "list.hoverBackground": "#104ca7",
    "list.dropBackground": "#02330e",
    "list.hoverForeground": "#ffffff",
    "list.activeSelectionForeground": "#ffffff",
    "list.activeSelectionBackground": "#141100",
    "tab.activeBackground": "#302001",
    "tab.inactiveBackground": "#000000",
    "tab.hoverForeground": "#ffffff",
    "tab.hoverBackground": "#695f01",
    "titleBar.border": "#2d79db"
    },
    "mssql.connections": [
        {
            "server": "{{put-server-name-here}}",
            "database": "{{put-database-name-here}}",
            "user": "{{put-username-here}}",
            "password": "",
            "id": "F5E10FAB-92EB-48E6-A6A5-81270F21A77E"
        }
    ],
    "workbench.editorAssociations": {
        "*.ipynb": "jupyter-notebook"
    },
    "notebook.cellToolbarLocation": {
        "default": "right",
        "jupyter-notebook": "right"
    },
    "jupyter.debugJustMyCode": true,
    "jupyter.contextualHelp.enabled": true,
    "jupyter.executionAnalysis.enabled": true,
    "jupyter.askForKernelRestart": false,
    "C_Cpp.default.intelliSenseMode": "gcc-x64",
    "dotnet.codeLens.enableReferencesCodeLens": true,
    "dotnet.codeLens.enableTestsCodeLens": true,
    "[csharp]": {
        "editor.defaultFormatter": "oleg-shilo.cs-script"
    },
    "settingsSync.ignoredExtensions": [
        "google.geminicodeassist"
    ],
    "zenMode.showTabs": "single",
    "extensions.autoUpdate": "off",
    "notebook.cellToolbarVisibility": "hover",
    "inlineChat.showDiff": false,
    "[json]": {
        "editor.defaultFormatter": "vscode.json-language-features"
    },
    "cs-script.engine.cscs": "C:\\Users\\teppler\\.dotnet\\tools\\.store\\cs-script.cli\\4.9.3\\cs-script.cli\\4.9.3\\tools\\net9.0\\any\\cscs.dll",
    "cs-script.engine.syntaxer": "C:\\Users\\teppler\\.dotnet\\tools\\.store\\cs-syntaxer\\3.2.4\\cs-syntaxer\\3.2.4\\tools\\net9.0\\any\\syntaxer.dll",
    "editor.minimap.enabled": false,
    "git.autofetch": true,
    "git.enableSmartCommit": true,
    "notebook.lineNumbers": "on",
    "workbench.colorTheme": "Blackboard",
    "mssql.connectionGroups": [
        {
            "name": "ROOT",
            "id": "DDED72A5-3463-43E8-A18E-B1D4932EA84B"
        }
    ],
    "git.confirmSync": false,
    "@azure.argTenant": "",
    "remote.defaultExtensionsIfInstalledLocally": [
        "GitHub.copilot",
        "GitHub.copilot-chat",
        "GitHub.vscode-pull-request-github"
    ],
}

```


## C-Sharp EditorConfig


```cs


[*.{blockshader,c,c++,c++m,cc,ccm,cginc,compute,cp,cpp,cppm,cu,cuh,cxx,cxxm,fx,fxh,h,h++,hh,hlsl,hlsli,hlslinc,hp,hpp,hxx,icc,inc,inl,ino,ipp,ixx,mpp,mq4,mq5,mqh,mxx,shaderFoundry,tcc,tpp,urtshader,usf,ush}]
indent_style = tab
indent_size = tab
tab_width = 4

[*.{appxmanifest,asax,ascx,aspx,axaml,axml,build,config,cs,cshtml,csproj,css,dbml,discomap,dtd,htm,html,js,jsproj,jsx,lsproj,master,njsproj,nuspec,paml,proj,props,razor,skin,StyleCop,targets,tasks,ts,tsx,vb,vbproj,xaml,xamlx,xml,xoml,xsd}]
indent_style = space
indent_size = 4
tab_width = 4

[*.{json,resjson,resw,resx}]
indent_style = space
indent_size = 2
tab_width = 2

[*]

# Standard properties
end_of_line = crlf
insert_final_newline = false

# Microsoft .NET properties
csharp_new_line_before_members_in_object_initializers = false
csharp_new_line_between_query_expression_clauses = false
csharp_preferred_modifier_order = private, protected, internal, public, virtual, override, static, readonly, abstract, sealed, extern, unsafe, volatile, async, new:warning
csharp_prefer_braces = true:warning
csharp_space_after_keywords_in_control_flow_statements = false
csharp_space_between_empty_square_brackets = true
csharp_space_between_method_call_empty_parameter_list_parentheses = true
csharp_space_between_method_call_parameter_list_parentheses = true
csharp_space_between_method_declaration_empty_parameter_list_parentheses = true
csharp_space_between_method_declaration_parameter_list_parentheses = true
csharp_space_between_parentheses = control_flow_statements,expressions,type_casts
csharp_space_between_square_brackets = true
csharp_style_namespace_declarations = block_scoped:warning
csharp_style_prefer_utf8_string_literals = true:suggestion
csharp_style_var_elsewhere = true:warning
csharp_style_var_for_built_in_types = true:warning
csharp_style_var_when_type_is_apparent = true:warning
csharp_using_directive_placement = inside_namespace:silent
dotnet_diagnostic.cs0067.severity = none
dotnet_diagnostic.cs0219.severity = none
dotnet_diagnostic.cs0414.severity = none
dotnet_diagnostic.cs8509.severity = none
dotnet_diagnostic.cs8601.severity = none
dotnet_diagnostic.cs8603.severity = none
dotnet_naming_rule.constants_rule.import_to_resharper = True
dotnet_naming_rule.constants_rule.resharper_description = Constant fields (not private)
dotnet_naming_rule.constants_rule.resharper_guid = 669e5282-fb4b-4e90-91e7-07d269d04b60
dotnet_naming_rule.constants_rule.severity = warning
dotnet_naming_rule.constants_rule.style = all_upper_style
dotnet_naming_rule.constants_rule.symbols = constants_symbols
dotnet_naming_rule.event_rule.import_to_resharper = True
dotnet_naming_rule.event_rule.resharper_description = Events
dotnet_naming_rule.event_rule.resharper_guid = 0c4c6401-2a1f-4db1-a21f-562f51542cf8
dotnet_naming_rule.event_rule.severity = none
dotnet_naming_rule.event_rule.style = upper_camel_case_style
dotnet_naming_rule.event_rule.symbols = event_symbols
dotnet_naming_rule.fields_rule.import_to_resharper = True
dotnet_naming_rule.fields_rule.resharper_description = Fields
dotnet_naming_rule.fields_rule.resharper_guid = 926293ce-b883-41b4-8605-3ed395e8dd14
dotnet_naming_rule.fields_rule.severity = warning
dotnet_naming_rule.fields_rule.style = lower_camel_case_style
dotnet_naming_rule.fields_rule.symbols = fields_symbols
dotnet_naming_rule.local_constants_rule.import_to_resharper = True
dotnet_naming_rule.local_constants_rule.resharper_description = Local constants
dotnet_naming_rule.local_constants_rule.resharper_guid = a4f433b8-abcd-4e55-a08f-82e78cef0f0c
dotnet_naming_rule.local_constants_rule.severity = warning
dotnet_naming_rule.local_constants_rule.style = all_upper_style
dotnet_naming_rule.local_constants_rule.symbols = local_constants_symbols
dotnet_naming_rule.local_variable_override_rule.import_to_resharper = False
dotnet_naming_rule.local_variable_override_rule.severity = warning
dotnet_naming_rule.local_variable_override_rule.style = lower_camel_case_style
dotnet_naming_rule.local_variable_override_rule.symbols = local_variable_override_symbols
dotnet_naming_rule.local_variable_override_rule_1.import_to_resharper = False
dotnet_naming_rule.local_variable_override_rule_1.severity = none
dotnet_naming_rule.local_variable_override_rule_1.style = upper_camel_case_style
dotnet_naming_rule.local_variable_override_rule_1.symbols = local_variable_override_symbols_1
dotnet_naming_rule.local_variable_rule.import_to_resharper = True
dotnet_naming_rule.local_variable_rule.resharper_description = Local Variable
dotnet_naming_rule.local_variable_rule.resharper_guid = a30bc222-8ac9-42ee-a31d-d2ccc62e0f1d
dotnet_naming_rule.local_variable_rule.severity = warning
dotnet_naming_rule.local_variable_rule.style = lower_camel_case_style_1
dotnet_naming_rule.local_variable_rule.symbols = local_variable_symbols
dotnet_naming_rule.local_variable_rule_1.import_to_resharper = True
dotnet_naming_rule.local_variable_rule_1.resharper_description = Local Variable
dotnet_naming_rule.local_variable_rule_1.resharper_guid = a30bc222-8ac9-42ee-a31d-d2ccc62e0f1d
dotnet_naming_rule.local_variable_rule_1.severity = warning
dotnet_naming_rule.local_variable_rule_1.style = lower_camel_case_style
dotnet_naming_rule.local_variable_rule_1.symbols = local_variable_symbols_1
dotnet_naming_rule.parameters_rule.import_to_resharper = True
dotnet_naming_rule.parameters_rule.resharper_description = Parameters
dotnet_naming_rule.parameters_rule.resharper_guid = 17d9b6c7-a4e4-4bbd-968e-c7cb1957796d
dotnet_naming_rule.parameters_rule.severity = warning
dotnet_naming_rule.parameters_rule.style = lower_camel_case_style_1
dotnet_naming_rule.parameters_rule.symbols = parameters_symbols
dotnet_naming_rule.private_constants_rule.import_to_resharper = True
dotnet_naming_rule.private_constants_rule.resharper_description = Constant fields (private)
dotnet_naming_rule.private_constants_rule.resharper_guid = 236f7aa5-7b06-43ca-bf2a-9b31bfcff09a
dotnet_naming_rule.private_constants_rule.severity = warning
dotnet_naming_rule.private_constants_rule.style = all_upper_style
dotnet_naming_rule.private_constants_rule.symbols = private_constants_symbols
dotnet_naming_rule.private_instance_fields_override_rule.import_to_resharper = False
dotnet_naming_rule.private_instance_fields_override_rule.severity = none
dotnet_naming_rule.private_instance_fields_override_rule.style = upper_camel_case_style
dotnet_naming_rule.private_instance_fields_override_rule.symbols = private_instance_fields_override_symbols
dotnet_naming_rule.private_instance_fields_override_rule_1.import_to_resharper = False
dotnet_naming_rule.private_instance_fields_override_rule_1.severity = warning
dotnet_naming_rule.private_instance_fields_override_rule_1.style = all_upper_style
dotnet_naming_rule.private_instance_fields_override_rule_1.symbols = private_instance_fields_override_symbols_1
dotnet_naming_rule.private_instance_fields_override_rule_10.import_to_resharper = False
dotnet_naming_rule.private_instance_fields_override_rule_10.severity = warning
dotnet_naming_rule.private_instance_fields_override_rule_10.style = upper_camel_case_style
dotnet_naming_rule.private_instance_fields_override_rule_10.symbols = private_instance_fields_override_symbols_10
dotnet_naming_rule.private_instance_fields_override_rule_11.import_to_resharper = False
dotnet_naming_rule.private_instance_fields_override_rule_11.severity = warning
dotnet_naming_rule.private_instance_fields_override_rule_11.style = lower_camel_case_style
dotnet_naming_rule.private_instance_fields_override_rule_11.symbols = private_instance_fields_override_symbols_11
dotnet_naming_rule.private_instance_fields_override_rule_12.import_to_resharper = False
dotnet_naming_rule.private_instance_fields_override_rule_12.severity = none
dotnet_naming_rule.private_instance_fields_override_rule_12.style = upper_camel_case_style
dotnet_naming_rule.private_instance_fields_override_rule_12.symbols = private_instance_fields_override_symbols_12
dotnet_naming_rule.private_instance_fields_override_rule_13.import_to_resharper = False
dotnet_naming_rule.private_instance_fields_override_rule_13.severity = warning
dotnet_naming_rule.private_instance_fields_override_rule_13.style = upper_camel_case_style
dotnet_naming_rule.private_instance_fields_override_rule_13.symbols = private_instance_fields_override_symbols_13
dotnet_naming_rule.private_instance_fields_override_rule_14.import_to_resharper = False
dotnet_naming_rule.private_instance_fields_override_rule_14.severity = warning
dotnet_naming_rule.private_instance_fields_override_rule_14.style = lower_camel_case_style
dotnet_naming_rule.private_instance_fields_override_rule_14.symbols = private_instance_fields_override_symbols_14
dotnet_naming_rule.private_instance_fields_override_rule_15.import_to_resharper = False
dotnet_naming_rule.private_instance_fields_override_rule_15.severity = none
dotnet_naming_rule.private_instance_fields_override_rule_15.style = upper_camel_case_style
dotnet_naming_rule.private_instance_fields_override_rule_15.symbols = private_instance_fields_override_symbols_15
dotnet_naming_rule.private_instance_fields_override_rule_2.import_to_resharper = False
dotnet_naming_rule.private_instance_fields_override_rule_2.severity = none
dotnet_naming_rule.private_instance_fields_override_rule_2.style = lower_camel_case_style
dotnet_naming_rule.private_instance_fields_override_rule_2.symbols = private_instance_fields_override_symbols_2
dotnet_naming_rule.private_instance_fields_override_rule_3.import_to_resharper = False
dotnet_naming_rule.private_instance_fields_override_rule_3.severity = none
dotnet_naming_rule.private_instance_fields_override_rule_3.style = upper_camel_case_style
dotnet_naming_rule.private_instance_fields_override_rule_3.symbols = private_instance_fields_override_symbols_3
dotnet_naming_rule.private_instance_fields_override_rule_4.import_to_resharper = False
dotnet_naming_rule.private_instance_fields_override_rule_4.severity = warning
dotnet_naming_rule.private_instance_fields_override_rule_4.style = upper_camel_case_style
dotnet_naming_rule.private_instance_fields_override_rule_4.symbols = private_instance_fields_override_symbols_4
dotnet_naming_rule.private_instance_fields_override_rule_5.import_to_resharper = False
dotnet_naming_rule.private_instance_fields_override_rule_5.severity = warning
dotnet_naming_rule.private_instance_fields_override_rule_5.style = lower_camel_case_style
dotnet_naming_rule.private_instance_fields_override_rule_5.symbols = private_instance_fields_override_symbols_5
dotnet_naming_rule.private_instance_fields_override_rule_6.import_to_resharper = False
dotnet_naming_rule.private_instance_fields_override_rule_6.severity = none
dotnet_naming_rule.private_instance_fields_override_rule_6.style = upper_camel_case_style
dotnet_naming_rule.private_instance_fields_override_rule_6.symbols = private_instance_fields_override_symbols_6
dotnet_naming_rule.private_instance_fields_override_rule_7.import_to_resharper = False
dotnet_naming_rule.private_instance_fields_override_rule_7.severity = warning
dotnet_naming_rule.private_instance_fields_override_rule_7.style = upper_camel_case_style
dotnet_naming_rule.private_instance_fields_override_rule_7.symbols = private_instance_fields_override_symbols_7
dotnet_naming_rule.private_instance_fields_override_rule_8.import_to_resharper = False
dotnet_naming_rule.private_instance_fields_override_rule_8.severity = warning
dotnet_naming_rule.private_instance_fields_override_rule_8.style = lower_camel_case_style
dotnet_naming_rule.private_instance_fields_override_rule_8.symbols = private_instance_fields_override_symbols_8
dotnet_naming_rule.private_instance_fields_override_rule_9.import_to_resharper = False
dotnet_naming_rule.private_instance_fields_override_rule_9.severity = none
dotnet_naming_rule.private_instance_fields_override_rule_9.style = upper_camel_case_style
dotnet_naming_rule.private_instance_fields_override_rule_9.symbols = private_instance_fields_override_symbols_9
dotnet_naming_rule.private_instance_fields_rule.import_to_resharper = True
dotnet_naming_rule.private_instance_fields_rule.resharper_description = Instance fields (private)
dotnet_naming_rule.private_instance_fields_rule.resharper_guid = 4a98fdf6-7d98-4f5a-afeb-ea44ad98c70c
dotnet_naming_rule.private_instance_fields_rule.severity = none
dotnet_naming_rule.private_instance_fields_rule.style = lower_camel_case_style
dotnet_naming_rule.private_instance_fields_rule.symbols = private_instance_fields_symbols
dotnet_naming_rule.private_instance_fields_rule_1.import_to_resharper = True
dotnet_naming_rule.private_instance_fields_rule_1.resharper_description = Instance fields (private)
dotnet_naming_rule.private_instance_fields_rule_1.resharper_guid = 4a98fdf6-7d98-4f5a-afeb-ea44ad98c70c
dotnet_naming_rule.private_instance_fields_rule_1.severity = warning
dotnet_naming_rule.private_instance_fields_rule_1.style = lower_camel_case_style
dotnet_naming_rule.private_instance_fields_rule_1.symbols = private_instance_fields_symbols_1
dotnet_naming_rule.private_instance_fields_rule_2.import_to_resharper = True
dotnet_naming_rule.private_instance_fields_rule_2.resharper_description = Instance fields (private)
dotnet_naming_rule.private_instance_fields_rule_2.resharper_guid = 4a98fdf6-7d98-4f5a-afeb-ea44ad98c70c
dotnet_naming_rule.private_instance_fields_rule_2.severity = warning
dotnet_naming_rule.private_instance_fields_rule_2.style = lower_camel_case_style
dotnet_naming_rule.private_instance_fields_rule_2.symbols = private_instance_fields_symbols_2
dotnet_naming_rule.private_instance_fields_rule_3.import_to_resharper = True
dotnet_naming_rule.private_instance_fields_rule_3.resharper_description = Instance fields (private)
dotnet_naming_rule.private_instance_fields_rule_3.resharper_guid = 4a98fdf6-7d98-4f5a-afeb-ea44ad98c70c
dotnet_naming_rule.private_instance_fields_rule_3.severity = warning
dotnet_naming_rule.private_instance_fields_rule_3.style = lower_camel_case_style
dotnet_naming_rule.private_instance_fields_rule_3.symbols = private_instance_fields_symbols_3
dotnet_naming_rule.private_instance_fields_rule_4.import_to_resharper = True
dotnet_naming_rule.private_instance_fields_rule_4.resharper_description = Instance fields (private)
dotnet_naming_rule.private_instance_fields_rule_4.resharper_guid = 4a98fdf6-7d98-4f5a-afeb-ea44ad98c70c
dotnet_naming_rule.private_instance_fields_rule_4.severity = warning
dotnet_naming_rule.private_instance_fields_rule_4.style = lower_camel_case_style
dotnet_naming_rule.private_instance_fields_rule_4.symbols = private_instance_fields_symbols_4
dotnet_naming_rule.private_static_fields_rule.import_to_resharper = True
dotnet_naming_rule.private_static_fields_rule.resharper_description = Static fields (private)
dotnet_naming_rule.private_static_fields_rule.resharper_guid = f9fce829-e6f4-4cb2-80f1-5497c44f51df
dotnet_naming_rule.private_static_fields_rule.severity = warning
dotnet_naming_rule.private_static_fields_rule.style = lower_camel_case_style
dotnet_naming_rule.private_static_fields_rule.symbols = private_static_fields_symbols
dotnet_naming_rule.private_static_readonly_override_rule.import_to_resharper = False
dotnet_naming_rule.private_static_readonly_override_rule.severity = warning
dotnet_naming_rule.private_static_readonly_override_rule.style = all_upper_style
dotnet_naming_rule.private_static_readonly_override_rule.symbols = private_static_readonly_override_symbols
dotnet_naming_rule.private_static_readonly_override_rule_1.import_to_resharper = False
dotnet_naming_rule.private_static_readonly_override_rule_1.severity = none
dotnet_naming_rule.private_static_readonly_override_rule_1.style = upper_camel_case_style
dotnet_naming_rule.private_static_readonly_override_rule_1.symbols = private_static_readonly_override_symbols_1
dotnet_naming_rule.private_static_readonly_rule.import_to_resharper = True
dotnet_naming_rule.private_static_readonly_rule.resharper_description = Static readonly fields (private)
dotnet_naming_rule.private_static_readonly_rule.resharper_guid = 15b5b1f1-457c-4ca6-b278-5615aedc07d3
dotnet_naming_rule.private_static_readonly_rule.severity = warning
dotnet_naming_rule.private_static_readonly_rule.style = lower_camel_case_style
dotnet_naming_rule.private_static_readonly_rule.symbols = private_static_readonly_symbols
dotnet_naming_rule.type_parameters_rule.import_to_resharper = True
dotnet_naming_rule.type_parameters_rule.resharper_description = Type parameters
dotnet_naming_rule.type_parameters_rule.resharper_guid = 2c62818f-621b-4425-adc9-78611099bfcb
dotnet_naming_rule.type_parameters_rule.severity = warning
dotnet_naming_rule.type_parameters_rule.style = t_upper_camel_case_style
dotnet_naming_rule.type_parameters_rule.symbols = type_parameters_symbols
dotnet_naming_style.all_lower_style.capitalization = all_lower
dotnet_naming_style.all_lower_style.word_separator = _
dotnet_naming_style.all_upper_style.capitalization = all_upper
dotnet_naming_style.all_upper_style.word_separator = _
dotnet_naming_style.lower_camel_case_style.capitalization = camel_case
dotnet_naming_style.lower_camel_case_style.required_prefix = _
dotnet_naming_style.lower_camel_case_style_1.capitalization = camel_case
dotnet_naming_style.t_upper_camel_case_style.capitalization = pascal_case
dotnet_naming_style.t_upper_camel_case_style.required_prefix = T
dotnet_naming_style.upper_camel_case_style.capitalization = pascal_case
dotnet_naming_symbols.constants_symbols.applicable_accessibilities = public,internal,protected,protected_internal,private_protected
dotnet_naming_symbols.constants_symbols.applicable_kinds = field
dotnet_naming_symbols.constants_symbols.required_modifiers = const
dotnet_naming_symbols.constants_symbols.resharper_applicable_kinds = constant_field
dotnet_naming_symbols.constants_symbols.resharper_required_modifiers = any
dotnet_naming_symbols.event_symbols.applicable_accessibilities = *
dotnet_naming_symbols.event_symbols.applicable_kinds = class,delegate,enum,event,field,interface,local,local_function,method,namespace,parameter,property,struct,type_parameter
dotnet_naming_symbols.event_symbols.resharper_applicable_kinds = namespace,class,struct,interface,enum,property,method,any_field,event,delegate,parameter,type_parameter,local,local_function
dotnet_naming_symbols.event_symbols.resharper_required_modifiers = any
dotnet_naming_symbols.fields_symbols.applicable_accessibilities = local,private,protected,protected_internal,private_protected
dotnet_naming_symbols.fields_symbols.applicable_kinds = local
dotnet_naming_symbols.fields_symbols.required_modifiers = const
dotnet_naming_symbols.fields_symbols.resharper_applicable_kinds = local_constant
dotnet_naming_symbols.fields_symbols.resharper_required_modifiers = any
dotnet_naming_symbols.local_constants_symbols.applicable_accessibilities = *
dotnet_naming_symbols.local_constants_symbols.applicable_kinds = local
dotnet_naming_symbols.local_constants_symbols.required_modifiers = const
dotnet_naming_symbols.local_constants_symbols.resharper_applicable_kinds = local_constant
dotnet_naming_symbols.local_constants_symbols.resharper_required_modifiers = any
dotnet_naming_symbols.local_variable_override_symbols.applicable_accessibilities = local,private,protected,protected_internal
dotnet_naming_symbols.local_variable_override_symbols.applicable_kinds = local
dotnet_naming_symbols.local_variable_override_symbols.required_modifiers = const
dotnet_naming_symbols.local_variable_override_symbols_1.applicable_accessibilities = local,public,internal,private,protected,protected_internal
dotnet_naming_symbols.local_variable_override_symbols_1.applicable_kinds = local
dotnet_naming_symbols.local_variable_override_symbols_1.required_modifiers = const
dotnet_naming_symbols.local_variable_symbols.applicable_accessibilities = local,public,internal,private,protected,protected_internal
dotnet_naming_symbols.local_variable_symbols.applicable_kinds = local,parameter
dotnet_naming_symbols.local_variable_symbols.resharper_applicable_kinds = local_variable,parameter
dotnet_naming_symbols.local_variable_symbols.resharper_required_modifiers = any
dotnet_naming_symbols.local_variable_symbols_1.applicable_accessibilities = local,public,internal,private,protected,protected_internal
dotnet_naming_symbols.local_variable_symbols_1.applicable_kinds = local
dotnet_naming_symbols.local_variable_symbols_1.resharper_applicable_kinds = local_variable,local_constant
dotnet_naming_symbols.local_variable_symbols_1.resharper_required_modifiers = any
dotnet_naming_symbols.parameters_symbols.applicable_accessibilities = internal,private,protected,protected_internal
dotnet_naming_symbols.parameters_symbols.applicable_kinds = parameter
dotnet_naming_symbols.parameters_symbols.resharper_applicable_kinds = parameter
dotnet_naming_symbols.parameters_symbols.resharper_required_modifiers = any
dotnet_naming_symbols.private_constants_symbols.applicable_accessibilities = private
dotnet_naming_symbols.private_constants_symbols.applicable_kinds = field
dotnet_naming_symbols.private_constants_symbols.required_modifiers = const
dotnet_naming_symbols.private_constants_symbols.resharper_applicable_kinds = constant_field
dotnet_naming_symbols.private_constants_symbols.resharper_required_modifiers = any
dotnet_naming_symbols.private_instance_fields_override_symbols.applicable_accessibilities = protected_internal
dotnet_naming_symbols.private_instance_fields_override_symbols.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_override_symbols.required_modifiers = static
dotnet_naming_symbols.private_instance_fields_override_symbols_1.applicable_accessibilities = protected,protected_internal,private_protected
dotnet_naming_symbols.private_instance_fields_override_symbols_1.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_override_symbols_1.required_modifiers = const,static
dotnet_naming_symbols.private_instance_fields_override_symbols_10.applicable_accessibilities = protected_internal
dotnet_naming_symbols.private_instance_fields_override_symbols_10.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_override_symbols_10.required_modifiers = static
dotnet_naming_symbols.private_instance_fields_override_symbols_11.applicable_accessibilities = private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_instance_fields_override_symbols_11.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_override_symbols_11.required_modifiers = static
dotnet_naming_symbols.private_instance_fields_override_symbols_12.applicable_accessibilities = private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_instance_fields_override_symbols_12.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_override_symbols_12.required_modifiers = static
dotnet_naming_symbols.private_instance_fields_override_symbols_13.applicable_accessibilities = protected_internal
dotnet_naming_symbols.private_instance_fields_override_symbols_13.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_override_symbols_13.required_modifiers = static
dotnet_naming_symbols.private_instance_fields_override_symbols_14.applicable_accessibilities = private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_instance_fields_override_symbols_14.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_override_symbols_14.required_modifiers = static
dotnet_naming_symbols.private_instance_fields_override_symbols_15.applicable_accessibilities = private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_instance_fields_override_symbols_15.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_override_symbols_15.required_modifiers = static
dotnet_naming_symbols.private_instance_fields_override_symbols_2.applicable_accessibilities = private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_instance_fields_override_symbols_2.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_override_symbols_2.required_modifiers = static
dotnet_naming_symbols.private_instance_fields_override_symbols_3.applicable_accessibilities = private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_instance_fields_override_symbols_3.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_override_symbols_3.required_modifiers = static
dotnet_naming_symbols.private_instance_fields_override_symbols_4.applicable_accessibilities = protected_internal
dotnet_naming_symbols.private_instance_fields_override_symbols_4.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_override_symbols_4.required_modifiers = static
dotnet_naming_symbols.private_instance_fields_override_symbols_5.applicable_accessibilities = private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_instance_fields_override_symbols_5.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_override_symbols_5.required_modifiers = static
dotnet_naming_symbols.private_instance_fields_override_symbols_6.applicable_accessibilities = private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_instance_fields_override_symbols_6.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_override_symbols_6.required_modifiers = static
dotnet_naming_symbols.private_instance_fields_override_symbols_7.applicable_accessibilities = protected_internal
dotnet_naming_symbols.private_instance_fields_override_symbols_7.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_override_symbols_7.required_modifiers = static
dotnet_naming_symbols.private_instance_fields_override_symbols_8.applicable_accessibilities = private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_instance_fields_override_symbols_8.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_override_symbols_8.required_modifiers = static
dotnet_naming_symbols.private_instance_fields_override_symbols_9.applicable_accessibilities = private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_instance_fields_override_symbols_9.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_override_symbols_9.required_modifiers = static
dotnet_naming_symbols.private_instance_fields_symbols.applicable_accessibilities = private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_instance_fields_symbols.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_symbols.resharper_applicable_kinds = field,readonly_field,constant_field,local_constant
dotnet_naming_symbols.private_instance_fields_symbols.resharper_required_modifiers = instance
dotnet_naming_symbols.private_instance_fields_symbols_1.applicable_accessibilities = private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_instance_fields_symbols_1.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_symbols_1.resharper_applicable_kinds = field,readonly_field,constant_field,local_constant
dotnet_naming_symbols.private_instance_fields_symbols_1.resharper_required_modifiers = instance
dotnet_naming_symbols.private_instance_fields_symbols_2.applicable_accessibilities = private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_instance_fields_symbols_2.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_symbols_2.resharper_applicable_kinds = field,readonly_field,constant_field,local_constant
dotnet_naming_symbols.private_instance_fields_symbols_2.resharper_required_modifiers = instance
dotnet_naming_symbols.private_instance_fields_symbols_3.applicable_accessibilities = private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_instance_fields_symbols_3.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_symbols_3.resharper_applicable_kinds = field,readonly_field,constant_field,local_constant
dotnet_naming_symbols.private_instance_fields_symbols_3.resharper_required_modifiers = instance
dotnet_naming_symbols.private_instance_fields_symbols_4.applicable_accessibilities = private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_instance_fields_symbols_4.applicable_kinds = field
dotnet_naming_symbols.private_instance_fields_symbols_4.resharper_applicable_kinds = field,readonly_field,constant_field,local_constant
dotnet_naming_symbols.private_instance_fields_symbols_4.resharper_required_modifiers = instance
dotnet_naming_symbols.private_static_fields_symbols.applicable_accessibilities = private
dotnet_naming_symbols.private_static_fields_symbols.applicable_kinds = field
dotnet_naming_symbols.private_static_fields_symbols.required_modifiers = static
dotnet_naming_symbols.private_static_fields_symbols.resharper_applicable_kinds = field,readonly_field,constant_field
dotnet_naming_symbols.private_static_fields_symbols.resharper_required_modifiers = static
dotnet_naming_symbols.private_static_readonly_override_symbols.applicable_accessibilities = internal,protected,protected_internal,private_protected
dotnet_naming_symbols.private_static_readonly_override_symbols.applicable_kinds = field
dotnet_naming_symbols.private_static_readonly_override_symbols.required_modifiers = const,static
dotnet_naming_symbols.private_static_readonly_override_symbols_1.applicable_accessibilities = internal,private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_static_readonly_override_symbols_1.applicable_kinds = field
dotnet_naming_symbols.private_static_readonly_override_symbols_1.required_modifiers = const,static
dotnet_naming_symbols.private_static_readonly_symbols.applicable_accessibilities = internal,private,protected,protected_internal,private_protected
dotnet_naming_symbols.private_static_readonly_symbols.applicable_kinds = field
dotnet_naming_symbols.private_static_readonly_symbols.required_modifiers = static
dotnet_naming_symbols.private_static_readonly_symbols.resharper_applicable_kinds = field,readonly_field
dotnet_naming_symbols.private_static_readonly_symbols.resharper_required_modifiers = static
dotnet_naming_symbols.type_parameters_symbols.applicable_accessibilities = *
dotnet_naming_symbols.type_parameters_symbols.applicable_kinds = type_parameter
dotnet_naming_symbols.type_parameters_symbols.resharper_applicable_kinds = type_parameter
dotnet_naming_symbols.type_parameters_symbols.resharper_required_modifiers = any
dotnet_style_parentheses_in_arithmetic_binary_operators = never_if_unnecessary:warning
dotnet_style_parentheses_in_other_binary_operators = always_for_clarity:warning
dotnet_style_parentheses_in_relational_binary_operators = never_if_unnecessary:warning
dotnet_style_require_accessibility_modifiers = for_non_interface_members:warning



```




## Python EditorConfig


```editorconfig

[*]
charset = utf-8
end_of_line = crlf
indent_size = 4
indent_style = tab
insert_final_newline = false
max_line_length = 100
tab_width = 4
ij_continuation_indent_size = 8
ij_formatter_off_tag = @formatter:off
ij_formatter_on_tag = @formatter:on
ij_formatter_tags_enabled = true
ij_smart_tabs = true
ij_visual_guides = 
ij_wrap_on_typing = false

[*.css]
ij_css_align_closing_brace_with_properties = false
ij_css_blank_lines_around_nested_selector = 1
ij_css_blank_lines_between_blocks = 1
ij_css_block_comment_add_space = true
ij_css_brace_placement = next_line
ij_css_enforce_quotes_on_format = true
ij_css_hex_color_long_format = true
ij_css_hex_color_lower_case = false
ij_css_hex_color_short_format = false
ij_css_hex_color_upper_case = true
ij_css_keep_blank_lines_in_code = 0
ij_css_keep_indents_on_empty_lines = true
ij_css_keep_single_line_blocks = false
ij_css_properties_order = font,font-family,font-size,font-weight,font-style,font-variant,font-size-adjust,font-stretch,line-height,position,z-index,top,right,bottom,left,display,visibility,float,clear,overflow,overflow-x,overflow-y,clip,zoom,align-content,align-items,align-self,flex,flex-flow,flex-basis,flex-direction,flex-grow,flex-shrink,flex-wrap,justify-content,order,box-sizing,width,min-width,max-width,height,min-height,max-height,margin,margin-top,margin-right,margin-bottom,margin-left,padding,padding-top,padding-right,padding-bottom,padding-left,table-layout,empty-cells,caption-side,border-spacing,border-collapse,list-style,list-style-position,list-style-type,list-style-image,content,quotes,counter-reset,counter-increment,resize,cursor,user-select,nav-index,nav-up,nav-right,nav-down,nav-left,transition,transition-delay,transition-timing-function,transition-duration,transition-property,transform,transform-origin,animation,animation-name,animation-duration,animation-play-state,animation-timing-function,animation-delay,animation-iteration-count,animation-direction,text-align,text-align-last,vertical-align,white-space,text-decoration,text-emphasis,text-emphasis-color,text-emphasis-style,text-emphasis-position,text-indent,text-justify,letter-spacing,word-spacing,text-outline,text-transform,text-wrap,text-overflow,text-overflow-ellipsis,text-overflow-mode,word-wrap,word-break,tab-size,hyphens,pointer-events,opacity,color,border,border-width,border-style,border-color,border-top,border-top-width,border-top-style,border-top-color,border-right,border-right-width,border-right-style,border-right-color,border-bottom,border-bottom-width,border-bottom-style,border-bottom-color,border-left,border-left-width,border-left-style,border-left-color,border-radius,border-top-left-radius,border-top-right-radius,border-bottom-right-radius,border-bottom-left-radius,border-image,border-image-source,border-image-slice,border-image-width,border-image-outset,border-image-repeat,outline,outline-width,outline-style,outline-color,outline-offset,background,background-color,background-image,background-repeat,background-attachment,background-position,background-position-x,background-position-y,background-clip,background-origin,background-size,box-decoration-break,box-shadow,text-shadow
ij_css_space_after_colon = true
ij_css_space_before_opening_brace = true
ij_css_use_double_quotes = true
ij_css_value_alignment = do_not_align

[*.csv]
ij_smart_tabs = false
ij_csv_enable_wide_character_detection = false
ij_csv_keep_indents_on_empty_lines = true
ij_csv_leading_white_spaces = false
ij_csv_space_after_separator = true
ij_csv_space_before_separator = false
ij_csv_tabularize = true
ij_csv_treat_ambiguous_characters_as_wide = false
ij_csv_trim_leading_white_spaces = false
ij_csv_trim_trailing_white_spaces = false
ij_csv_white_spaces_outside_quotes = true
ij_csv_wrap_long_lines = false

[*.less]
ij_smart_tabs = false
ij_less_align_closing_brace_with_properties = false
ij_less_blank_lines_around_nested_selector = 1
ij_less_blank_lines_between_blocks = 1
ij_less_block_comment_add_space = false
ij_less_brace_placement = 0
ij_less_enforce_quotes_on_format = false
ij_less_hex_color_long_format = false
ij_less_hex_color_lower_case = false
ij_less_hex_color_short_format = false
ij_less_hex_color_upper_case = false
ij_less_keep_blank_lines_in_code = 2
ij_less_keep_indents_on_empty_lines = true
ij_less_keep_single_line_blocks = false
ij_less_line_comment_add_space = false
ij_less_line_comment_at_first_column = false
ij_less_properties_order = font,font-family,font-size,font-weight,font-style,font-variant,font-size-adjust,font-stretch,line-height,position,z-index,top,right,bottom,left,display,visibility,float,clear,overflow,overflow-x,overflow-y,clip,zoom,align-content,align-items,align-self,flex,flex-flow,flex-basis,flex-direction,flex-grow,flex-shrink,flex-wrap,justify-content,order,box-sizing,width,min-width,max-width,height,min-height,max-height,margin,margin-top,margin-right,margin-bottom,margin-left,padding,padding-top,padding-right,padding-bottom,padding-left,table-layout,empty-cells,caption-side,border-spacing,border-collapse,list-style,list-style-position,list-style-type,list-style-image,content,quotes,counter-reset,counter-increment,resize,cursor,user-select,nav-index,nav-up,nav-right,nav-down,nav-left,transition,transition-delay,transition-timing-function,transition-duration,transition-property,transform,transform-origin,animation,animation-name,animation-duration,animation-play-state,animation-timing-function,animation-delay,animation-iteration-count,animation-direction,text-align,text-align-last,vertical-align,white-space,text-decoration,text-emphasis,text-emphasis-color,text-emphasis-style,text-emphasis-position,text-indent,text-justify,letter-spacing,word-spacing,text-outline,text-transform,text-wrap,text-overflow,text-overflow-ellipsis,text-overflow-mode,word-wrap,word-break,tab-size,hyphens,pointer-events,opacity,color,border,border-width,border-style,border-color,border-top,border-top-width,border-top-style,border-top-color,border-right,border-right-width,border-right-style,border-right-color,border-bottom,border-bottom-width,border-bottom-style,border-bottom-color,border-left,border-left-width,border-left-style,border-left-color,border-radius,border-top-left-radius,border-top-right-radius,border-bottom-right-radius,border-bottom-left-radius,border-image,border-image-source,border-image-slice,border-image-width,border-image-outset,border-image-repeat,outline,outline-width,outline-style,outline-color,outline-offset,background,background-color,background-image,background-repeat,background-attachment,background-position,background-position-x,background-position-y,background-clip,background-origin,background-size,box-decoration-break,box-shadow,text-shadow
ij_less_space_after_colon = true
ij_less_space_before_opening_brace = true
ij_less_use_double_quotes = true
ij_less_value_alignment = 0

[*.pp]
indent_size = 2
indent_style = space
tab_width = 2
ij_continuation_indent_size = 2
ij_smart_tabs = false
ij_puppet_keep_indents_on_empty_lines = false

[*.properties]
ij_properties_align_group_field_declarations = false
ij_properties_keep_blank_lines = false
ij_properties_key_value_delimiter = equals
ij_properties_spaces_around_key_value_delimiter = false

[*.sass]
ij_smart_tabs = false
ij_sass_align_closing_brace_with_properties = false
ij_sass_blank_lines_around_nested_selector = 1
ij_sass_blank_lines_between_blocks = 1
ij_sass_brace_placement = 0
ij_sass_enforce_quotes_on_format = false
ij_sass_hex_color_long_format = false
ij_sass_hex_color_lower_case = false
ij_sass_hex_color_short_format = false
ij_sass_hex_color_upper_case = false
ij_sass_keep_blank_lines_in_code = 2
ij_sass_keep_indents_on_empty_lines = true
ij_sass_keep_single_line_blocks = false
ij_sass_line_comment_add_space = false
ij_sass_line_comment_at_first_column = false
ij_sass_properties_order = font,font-family,font-size,font-weight,font-style,font-variant,font-size-adjust,font-stretch,line-height,position,z-index,top,right,bottom,left,display,visibility,float,clear,overflow,overflow-x,overflow-y,clip,zoom,align-content,align-items,align-self,flex,flex-flow,flex-basis,flex-direction,flex-grow,flex-shrink,flex-wrap,justify-content,order,box-sizing,width,min-width,max-width,height,min-height,max-height,margin,margin-top,margin-right,margin-bottom,margin-left,padding,padding-top,padding-right,padding-bottom,padding-left,table-layout,empty-cells,caption-side,border-spacing,border-collapse,list-style,list-style-position,list-style-type,list-style-image,content,quotes,counter-reset,counter-increment,resize,cursor,user-select,nav-index,nav-up,nav-right,nav-down,nav-left,transition,transition-delay,transition-timing-function,transition-duration,transition-property,transform,transform-origin,animation,animation-name,animation-duration,animation-play-state,animation-timing-function,animation-delay,animation-iteration-count,animation-direction,text-align,text-align-last,vertical-align,white-space,text-decoration,text-emphasis,text-emphasis-color,text-emphasis-style,text-emphasis-position,text-indent,text-justify,letter-spacing,word-spacing,text-outline,text-transform,text-wrap,text-overflow,text-overflow-ellipsis,text-overflow-mode,word-wrap,word-break,tab-size,hyphens,pointer-events,opacity,color,border,border-width,border-style,border-color,border-top,border-top-width,border-top-style,border-top-color,border-right,border-right-width,border-right-style,border-right-color,border-bottom,border-bottom-width,border-bottom-style,border-bottom-color,border-left,border-left-width,border-left-style,border-left-color,border-radius,border-top-left-radius,border-top-right-radius,border-bottom-right-radius,border-bottom-left-radius,border-image,border-image-source,border-image-slice,border-image-width,border-image-outset,border-image-repeat,outline,outline-width,outline-style,outline-color,outline-offset,background,background-color,background-image,background-repeat,background-attachment,background-position,background-position-x,background-position-y,background-clip,background-origin,background-size,box-decoration-break,box-shadow,text-shadow
ij_sass_space_after_colon = true
ij_sass_space_before_opening_brace = true
ij_sass_use_double_quotes = true
ij_sass_value_alignment = 0

[*.scss]
ij_smart_tabs = false
ij_scss_align_closing_brace_with_properties = false
ij_scss_blank_lines_around_nested_selector = 1
ij_scss_blank_lines_between_blocks = 1
ij_scss_block_comment_add_space = false
ij_scss_brace_placement = 0
ij_scss_enforce_quotes_on_format = false
ij_scss_hex_color_long_format = false
ij_scss_hex_color_lower_case = false
ij_scss_hex_color_short_format = false
ij_scss_hex_color_upper_case = false
ij_scss_keep_blank_lines_in_code = 2
ij_scss_keep_indents_on_empty_lines = true
ij_scss_keep_single_line_blocks = false
ij_scss_line_comment_add_space = false
ij_scss_line_comment_at_first_column = false
ij_scss_properties_order = font,font-family,font-size,font-weight,font-style,font-variant,font-size-adjust,font-stretch,line-height,position,z-index,top,right,bottom,left,display,visibility,float,clear,overflow,overflow-x,overflow-y,clip,zoom,align-content,align-items,align-self,flex,flex-flow,flex-basis,flex-direction,flex-grow,flex-shrink,flex-wrap,justify-content,order,box-sizing,width,min-width,max-width,height,min-height,max-height,margin,margin-top,margin-right,margin-bottom,margin-left,padding,padding-top,padding-right,padding-bottom,padding-left,table-layout,empty-cells,caption-side,border-spacing,border-collapse,list-style,list-style-position,list-style-type,list-style-image,content,quotes,counter-reset,counter-increment,resize,cursor,user-select,nav-index,nav-up,nav-right,nav-down,nav-left,transition,transition-delay,transition-timing-function,transition-duration,transition-property,transform,transform-origin,animation,animation-name,animation-duration,animation-play-state,animation-timing-function,animation-delay,animation-iteration-count,animation-direction,text-align,text-align-last,vertical-align,white-space,text-decoration,text-emphasis,text-emphasis-color,text-emphasis-style,text-emphasis-position,text-indent,text-justify,letter-spacing,word-spacing,text-outline,text-transform,text-wrap,text-overflow,text-overflow-ellipsis,text-overflow-mode,word-wrap,word-break,tab-size,hyphens,pointer-events,opacity,color,border,border-width,border-style,border-color,border-top,border-top-width,border-top-style,border-top-color,border-right,border-right-width,border-right-style,border-right-color,border-bottom,border-bottom-width,border-bottom-style,border-bottom-color,border-left,border-left-width,border-left-style,border-left-color,border-radius,border-top-left-radius,border-top-right-radius,border-bottom-right-radius,border-bottom-left-radius,border-image,border-image-source,border-image-slice,border-image-width,border-image-outset,border-image-repeat,outline,outline-width,outline-style,outline-color,outline-offset,background,background-color,background-image,background-repeat,background-attachment,background-position,background-position-x,background-position-y,background-clip,background-origin,background-size,box-decoration-break,box-shadow,text-shadow
ij_scss_space_after_colon = true
ij_scss_space_before_opening_brace = true
ij_scss_use_double_quotes = true
ij_scss_value_alignment = 0


[.editorconfig]
ij_editorconfig_align_group_field_declarations = false
ij_editorconfig_space_after_colon = true
ij_editorconfig_space_after_comma = true
ij_editorconfig_space_before_colon = false
ij_editorconfig_space_before_comma = false
ij_editorconfig_spaces_around_assignment_operators = true

[{*.ant,*.fxml,*.jhm,*.jnlp,*.jrxml,*.rng,*.tld,*.wsdl,*.xml,*.xsd,*.xsl,*.xslt,*.xul}]
ij_xml_align_attributes = true
ij_xml_align_text = false
ij_xml_attribute_wrap = normal
ij_xml_block_comment_add_space = false
ij_xml_block_comment_at_first_column = true
ij_xml_keep_blank_lines = 1
ij_xml_keep_indents_on_empty_lines = true
ij_xml_keep_line_breaks = true
ij_xml_keep_line_breaks_in_text = true
ij_xml_keep_whitespaces = false
ij_xml_keep_whitespaces_around_cdata = preserve
ij_xml_keep_whitespaces_inside_cdata = false
ij_xml_line_comment_at_first_column = true
ij_xml_space_after_tag_name = false
ij_xml_space_around_equals_in_attribute = false
ij_xml_space_inside_empty_tag = false
ij_xml_text_wrap = normal

[{*.ats,*.cts,*.mts,*.ts}]
ij_typescript_align_imports = false
ij_typescript_align_multiline_array_initializer_expression = false
ij_typescript_align_multiline_binary_operation = false
ij_typescript_align_multiline_chained_methods = false
ij_typescript_align_multiline_extends_list = false
ij_typescript_align_multiline_for = true
ij_typescript_align_multiline_parameters = true
ij_typescript_align_multiline_parameters_in_calls = false
ij_typescript_align_multiline_ternary_operation = false
ij_typescript_align_object_properties = 0
ij_typescript_align_union_types = false
ij_typescript_align_var_statements = 0
ij_typescript_array_initializer_new_line_after_left_brace = false
ij_typescript_array_initializer_right_brace_on_new_line = false
ij_typescript_array_initializer_wrap = off
ij_typescript_assignment_wrap = off
ij_typescript_binary_operation_sign_on_next_line = false
ij_typescript_binary_operation_wrap = off
ij_typescript_blacklist_imports = rxjs/Rx,node_modules/**,**/node_modules/**,@angular/material,@angular/material/typings/**
ij_typescript_blank_lines_after_imports = 1
ij_typescript_blank_lines_around_class = 1
ij_typescript_blank_lines_around_field = 0
ij_typescript_blank_lines_around_field_in_interface = 0
ij_typescript_blank_lines_around_function = 1
ij_typescript_blank_lines_around_method = 1
ij_typescript_blank_lines_around_method_in_interface = 1
ij_typescript_block_brace_style = next_line
ij_typescript_block_comment_add_space = false
ij_typescript_block_comment_at_first_column = true
ij_typescript_call_parameters_new_line_after_left_paren = false
ij_typescript_call_parameters_right_paren_on_new_line = false
ij_typescript_call_parameters_wrap = off
ij_typescript_catch_on_new_line = true
ij_typescript_chained_call_dot_on_new_line = true
ij_typescript_class_brace_style = next_line
ij_typescript_class_decorator_wrap = split_into_lines
ij_typescript_class_field_decorator_wrap = off
ij_typescript_class_method_decorator_wrap = off
ij_typescript_comma_on_new_line = false
ij_typescript_do_while_brace_force = always
ij_typescript_else_on_new_line = false
ij_typescript_enforce_trailing_comma = keep
ij_typescript_enum_constants_wrap = on_every_item
ij_typescript_extends_keyword_wrap = off
ij_typescript_extends_list_wrap = normal
ij_typescript_field_prefix = _
ij_typescript_file_name_style = relaxed
ij_typescript_finally_on_new_line = true
ij_typescript_for_brace_force = always
ij_typescript_for_statement_new_line_after_left_paren = false
ij_typescript_for_statement_right_paren_on_new_line = false
ij_typescript_for_statement_wrap = off
ij_typescript_force_quote_style = false
ij_typescript_force_semicolon_style = false
ij_typescript_function_expression_brace_style = next_line
ij_typescript_function_parameter_decorator_wrap = off
ij_typescript_if_brace_force = always
ij_typescript_import_merge_members = global
ij_typescript_import_prefer_absolute_path = global
ij_typescript_import_sort_members = true
ij_typescript_import_sort_module_name = false
ij_typescript_import_use_node_resolution = true
ij_typescript_imports_wrap = on_every_item
ij_typescript_indent_case_from_switch = true
ij_typescript_indent_chained_calls = true
ij_typescript_indent_package_children = 0
ij_typescript_jsdoc_include_types = false
ij_typescript_jsx_attribute_value = braces
ij_typescript_keep_blank_lines_in_code = 0
ij_typescript_keep_first_column_comment = true
ij_typescript_keep_indents_on_empty_lines = true
ij_typescript_keep_line_breaks = true
ij_typescript_keep_simple_blocks_in_one_line = true
ij_typescript_keep_simple_methods_in_one_line = true
ij_typescript_line_comment_add_space = true
ij_typescript_line_comment_at_first_column = false
ij_typescript_method_brace_style = next_line
ij_typescript_method_call_chain_wrap = off
ij_typescript_method_parameters_new_line_after_left_paren = false
ij_typescript_method_parameters_right_paren_on_new_line = false
ij_typescript_method_parameters_wrap = off
ij_typescript_object_literal_wrap = on_every_item
ij_typescript_object_types_wrap = on_every_item
ij_typescript_parentheses_expression_new_line_after_left_paren = false
ij_typescript_parentheses_expression_right_paren_on_new_line = false
ij_typescript_place_assignment_sign_on_next_line = false
ij_typescript_prefer_as_type_cast = false
ij_typescript_prefer_explicit_types_function_expression_returns = false
ij_typescript_prefer_explicit_types_function_returns = false
ij_typescript_prefer_explicit_types_vars_fields = false
ij_typescript_prefer_parameters_wrap = false
ij_typescript_property_prefix = 
ij_typescript_reformat_c_style_comments = true
ij_typescript_space_after_colon = true
ij_typescript_space_after_comma = true
ij_typescript_space_after_dots_in_rest_parameter = false
ij_typescript_space_after_generator_mult = true
ij_typescript_space_after_property_colon = true
ij_typescript_space_after_quest = true
ij_typescript_space_after_type_colon = true
ij_typescript_space_after_unary_not = false
ij_typescript_space_before_async_arrow_lparen = false
ij_typescript_space_before_catch_keyword = true
ij_typescript_space_before_catch_left_brace = false
ij_typescript_space_before_catch_parentheses = false
ij_typescript_space_before_class_lbrace = false
ij_typescript_space_before_class_left_brace = true
ij_typescript_space_before_colon = true
ij_typescript_space_before_comma = false
ij_typescript_space_before_do_left_brace = false
ij_typescript_space_before_else_keyword = true
ij_typescript_space_before_else_left_brace = false
ij_typescript_space_before_finally_keyword = true
ij_typescript_space_before_finally_left_brace = false
ij_typescript_space_before_for_left_brace = false
ij_typescript_space_before_for_parentheses = false
ij_typescript_space_before_for_semicolon = false
ij_typescript_space_before_function_left_parenth = false
ij_typescript_space_before_generator_mult = false
ij_typescript_space_before_if_left_brace = false
ij_typescript_space_before_if_parentheses = false
ij_typescript_space_before_method_call_parentheses = false
ij_typescript_space_before_method_left_brace = false
ij_typescript_space_before_method_parentheses = false
ij_typescript_space_before_property_colon = false
ij_typescript_space_before_quest = true
ij_typescript_space_before_switch_left_brace = false
ij_typescript_space_before_switch_parentheses = false
ij_typescript_space_before_try_left_brace = false
ij_typescript_space_before_type_colon = false
ij_typescript_space_before_unary_not = false
ij_typescript_space_before_while_keyword = true
ij_typescript_space_before_while_left_brace = false
ij_typescript_space_before_while_parentheses = false
ij_typescript_spaces_around_additive_operators = true
ij_typescript_spaces_around_arrow_function_operator = true
ij_typescript_spaces_around_assignment_operators = true
ij_typescript_spaces_around_bitwise_operators = true
ij_typescript_spaces_around_equality_operators = true
ij_typescript_spaces_around_logical_operators = true
ij_typescript_spaces_around_multiplicative_operators = true
ij_typescript_spaces_around_relational_operators = true
ij_typescript_spaces_around_shift_operators = true
ij_typescript_spaces_around_unary_operator = false
ij_typescript_spaces_within_array_initializer_brackets = true
ij_typescript_spaces_within_brackets = true
ij_typescript_spaces_within_catch_parentheses = true
ij_typescript_spaces_within_for_parentheses = true
ij_typescript_spaces_within_if_parentheses = true
ij_typescript_spaces_within_imports = true
ij_typescript_spaces_within_interpolation_expressions = true
ij_typescript_spaces_within_method_call_parentheses = true
ij_typescript_spaces_within_method_parentheses = true
ij_typescript_spaces_within_object_literal_braces = true
ij_typescript_spaces_within_object_type_braces = true
ij_typescript_spaces_within_parentheses = true
ij_typescript_spaces_within_switch_parentheses = true
ij_typescript_spaces_within_type_assertion = true
ij_typescript_spaces_within_union_types = true
ij_typescript_spaces_within_while_parentheses = true
ij_typescript_special_else_if_treatment = true
ij_typescript_ternary_operation_signs_on_next_line = true
ij_typescript_ternary_operation_wrap = split_into_lines
ij_typescript_union_types_wrap = on_every_item
ij_typescript_use_chained_calls_group_indents = false
ij_typescript_use_double_quotes = true
ij_typescript_use_explicit_js_extension = auto
ij_typescript_use_import_type = auto
ij_typescript_use_path_mapping = always
ij_typescript_use_public_modifier = true
ij_typescript_use_semicolon_after_statement = true
ij_typescript_var_declaration_wrap = normal
ij_typescript_while_brace_force = always
ij_typescript_while_on_new_line = true
ij_typescript_wrap_comments = true


[{*.cjs,*.es6,*.js,*.mjs}]
ij_javascript_align_imports = false
ij_javascript_align_multiline_array_initializer_expression = false
ij_javascript_align_multiline_binary_operation = false
ij_javascript_align_multiline_chained_methods = false
ij_javascript_align_multiline_extends_list = false
ij_javascript_align_multiline_for = true
ij_javascript_align_multiline_parameters = true
ij_javascript_align_multiline_parameters_in_calls = false
ij_javascript_align_multiline_ternary_operation = false
ij_javascript_align_object_properties = 0
ij_javascript_align_union_types = false
ij_javascript_align_var_statements = 0
ij_javascript_array_initializer_new_line_after_left_brace = false
ij_javascript_array_initializer_right_brace_on_new_line = false
ij_javascript_array_initializer_wrap = off
ij_javascript_assignment_wrap = off
ij_javascript_binary_operation_sign_on_next_line = false
ij_javascript_binary_operation_wrap = off
ij_javascript_blacklist_imports = rxjs/Rx,node_modules/**,**/node_modules/**,@angular/material,@angular/material/typings/**
ij_javascript_blank_lines_after_imports = 1
ij_javascript_blank_lines_around_class = 1
ij_javascript_blank_lines_around_field = 0
ij_javascript_blank_lines_around_function = 1
ij_javascript_blank_lines_around_method = 1
ij_javascript_block_brace_style = next_line
ij_javascript_block_comment_add_space = false
ij_javascript_block_comment_at_first_column = true
ij_javascript_call_parameters_new_line_after_left_paren = false
ij_javascript_call_parameters_right_paren_on_new_line = false
ij_javascript_call_parameters_wrap = off
ij_javascript_catch_on_new_line = true
ij_javascript_chained_call_dot_on_new_line = true
ij_javascript_class_brace_style = next_line
ij_javascript_class_decorator_wrap = split_into_lines
ij_javascript_class_field_decorator_wrap = off
ij_javascript_class_method_decorator_wrap = off
ij_javascript_comma_on_new_line = false
ij_javascript_do_while_brace_force = always
ij_javascript_else_on_new_line = false
ij_javascript_enforce_trailing_comma = keep
ij_javascript_extends_keyword_wrap = off
ij_javascript_extends_list_wrap = off
ij_javascript_field_prefix = _
ij_javascript_file_name_style = relaxed
ij_javascript_finally_on_new_line = true
ij_javascript_for_brace_force = always
ij_javascript_for_statement_new_line_after_left_paren = false
ij_javascript_for_statement_right_paren_on_new_line = false
ij_javascript_for_statement_wrap = off
ij_javascript_force_quote_style = false
ij_javascript_force_semicolon_style = false
ij_javascript_function_expression_brace_style = next_line
ij_javascript_function_parameter_decorator_wrap = off
ij_javascript_if_brace_force = always
ij_javascript_import_merge_members = global
ij_javascript_import_prefer_absolute_path = global
ij_javascript_import_sort_members = true
ij_javascript_import_sort_module_name = false
ij_javascript_import_use_node_resolution = true
ij_javascript_imports_wrap = on_every_item
ij_javascript_indent_case_from_switch = true
ij_javascript_indent_chained_calls = true
ij_javascript_indent_package_children = 0
ij_javascript_jsx_attribute_value = braces
ij_javascript_keep_blank_lines_in_code = 1
ij_javascript_keep_first_column_comment = true
ij_javascript_keep_indents_on_empty_lines = true
ij_javascript_keep_line_breaks = true
ij_javascript_keep_simple_blocks_in_one_line = false
ij_javascript_keep_simple_methods_in_one_line = false
ij_javascript_line_comment_add_space = true
ij_javascript_line_comment_at_first_column = false
ij_javascript_method_brace_style = next_line
ij_javascript_method_call_chain_wrap = off
ij_javascript_method_parameters_new_line_after_left_paren = false
ij_javascript_method_parameters_right_paren_on_new_line = false
ij_javascript_method_parameters_wrap = off
ij_javascript_object_literal_wrap = on_every_item
ij_javascript_object_types_wrap = on_every_item
ij_javascript_parentheses_expression_new_line_after_left_paren = false
ij_javascript_parentheses_expression_right_paren_on_new_line = false
ij_javascript_place_assignment_sign_on_next_line = false
ij_javascript_prefer_as_type_cast = false
ij_javascript_prefer_explicit_types_function_expression_returns = false
ij_javascript_prefer_explicit_types_function_returns = false
ij_javascript_prefer_explicit_types_vars_fields = false
ij_javascript_prefer_parameters_wrap = false
ij_javascript_property_prefix = 
ij_javascript_reformat_c_style_comments = false
ij_javascript_space_after_colon = true
ij_javascript_space_after_comma = true
ij_javascript_space_after_dots_in_rest_parameter = false
ij_javascript_space_after_generator_mult = true
ij_javascript_space_after_property_colon = true
ij_javascript_space_after_quest = true
ij_javascript_space_after_type_colon = true
ij_javascript_space_after_unary_not = false
ij_javascript_space_before_async_arrow_lparen = false
ij_javascript_space_before_catch_keyword = true
ij_javascript_space_before_catch_left_brace = false
ij_javascript_space_before_catch_parentheses = false
ij_javascript_space_before_class_lbrace = false
ij_javascript_space_before_class_left_brace = true
ij_javascript_space_before_colon = true
ij_javascript_space_before_comma = false
ij_javascript_space_before_do_left_brace = false
ij_javascript_space_before_else_keyword = true
ij_javascript_space_before_else_left_brace = false
ij_javascript_space_before_finally_keyword = true
ij_javascript_space_before_finally_left_brace = false
ij_javascript_space_before_for_left_brace = false
ij_javascript_space_before_for_parentheses = false
ij_javascript_space_before_for_semicolon = false
ij_javascript_space_before_function_left_parenth = false
ij_javascript_space_before_generator_mult = false
ij_javascript_space_before_if_left_brace = false
ij_javascript_space_before_if_parentheses = false
ij_javascript_space_before_method_call_parentheses = false
ij_javascript_space_before_method_left_brace = false
ij_javascript_space_before_method_parentheses = false
ij_javascript_space_before_property_colon = false
ij_javascript_space_before_quest = true
ij_javascript_space_before_switch_left_brace = false
ij_javascript_space_before_switch_parentheses = false
ij_javascript_space_before_try_left_brace = false
ij_javascript_space_before_type_colon = false
ij_javascript_space_before_unary_not = false
ij_javascript_space_before_while_keyword = true
ij_javascript_space_before_while_left_brace = false
ij_javascript_space_before_while_parentheses = false
ij_javascript_spaces_around_additive_operators = true
ij_javascript_spaces_around_arrow_function_operator = true
ij_javascript_spaces_around_assignment_operators = true
ij_javascript_spaces_around_bitwise_operators = true
ij_javascript_spaces_around_equality_operators = true
ij_javascript_spaces_around_logical_operators = true
ij_javascript_spaces_around_multiplicative_operators = true
ij_javascript_spaces_around_relational_operators = true
ij_javascript_spaces_around_shift_operators = true
ij_javascript_spaces_around_unary_operator = false
ij_javascript_spaces_within_array_initializer_brackets = true
ij_javascript_spaces_within_brackets = true
ij_javascript_spaces_within_catch_parentheses = true
ij_javascript_spaces_within_for_parentheses = true
ij_javascript_spaces_within_if_parentheses = true
ij_javascript_spaces_within_imports = true
ij_javascript_spaces_within_interpolation_expressions = true
ij_javascript_spaces_within_method_call_parentheses = true
ij_javascript_spaces_within_method_parentheses = true
ij_javascript_spaces_within_object_literal_braces = true
ij_javascript_spaces_within_object_type_braces = true
ij_javascript_spaces_within_parentheses = true
ij_javascript_spaces_within_switch_parentheses = true
ij_javascript_spaces_within_type_assertion = false
ij_javascript_spaces_within_union_types = true
ij_javascript_spaces_within_while_parentheses = true
ij_javascript_special_else_if_treatment = true
ij_javascript_ternary_operation_signs_on_next_line = true
ij_javascript_ternary_operation_wrap = split_into_lines
ij_javascript_union_types_wrap = on_every_item
ij_javascript_use_chained_calls_group_indents = false
ij_javascript_use_double_quotes = true
ij_javascript_use_explicit_js_extension = auto
ij_javascript_use_import_type = auto
ij_javascript_use_path_mapping = always
ij_javascript_use_public_modifier = false
ij_javascript_use_semicolon_after_statement = true
ij_javascript_var_declaration_wrap = normal
ij_javascript_while_brace_force = always
ij_javascript_while_on_new_line = true
ij_javascript_wrap_comments = true

[{*.har,*.jsb2,*.jsb3,*.json,*.jsonc,*.postman_collection,*.postman_collection.json,*.postman_environment,*.postman_environment.json,.babelrc,.eslintrc,.prettierrc,.stylelintrc,.ws-context,jest.config}]
ij_json_array_wrapping = split_into_lines
ij_json_keep_blank_lines_in_code = 0
ij_json_keep_indents_on_empty_lines = true
ij_json_keep_line_breaks = true
ij_json_keep_trailing_comma = false
ij_json_object_wrapping = split_into_lines
ij_json_property_alignment = do_not_align
ij_json_space_after_colon = true
ij_json_space_after_comma = true
ij_json_space_before_colon = false
ij_json_space_before_comma = false
ij_json_spaces_within_braces = true
ij_json_spaces_within_brackets = true
ij_json_wrap_long_lines = false

[{*.htm,*.html,*.sht,*.shtm,*.shtml}]
ij_html_add_new_line_before_tags = body,div,p,form,h1,h2,h3
ij_html_align_attributes = true
ij_html_align_text = true
ij_html_attribute_wrap = normal
ij_html_block_comment_add_space = false
ij_html_block_comment_at_first_column = true
ij_html_do_not_align_children_of_min_lines = 0
ij_html_do_not_break_if_inline_tags = title,h1,h2,h3,h4,h5,h6,p
ij_html_do_not_indent_children_of_tags = html,body,thead,tbody,tfoot
ij_html_enforce_quotes = true
ij_html_inline_tags = a,abbr,acronym,b,basefont,bdo,big,br,cite,cite,code,dfn,em,font,i,img,input,kbd,label,q,s,samp,select,small,span,strike,strong,sub,sup,textarea,tt,u,var
ij_html_keep_blank_lines = 1
ij_html_keep_indents_on_empty_lines = true
ij_html_keep_line_breaks = false
ij_html_keep_line_breaks_in_text = true
ij_html_keep_whitespaces = false
ij_html_keep_whitespaces_inside = span,pre,textarea
ij_html_line_comment_at_first_column = true
ij_html_new_line_after_last_attribute = never
ij_html_new_line_before_first_attribute = never
ij_html_quote_style = double
ij_html_remove_new_line_before_tags = br
ij_html_space_after_tag_name = false
ij_html_space_around_equality_in_attribute = false
ij_html_space_inside_empty_tag = false
ij_html_text_wrap = normal

[{*.http,*.rest}]
ij_continuation_indent_size = 4
ij_http-request_call_parameters_wrap = normal
ij_http-request_method_parameters_wrap = split_into_lines
ij_http-request_space_before_comma = true
ij_http-request_spaces_around_assignment_operators = true

[{*.markdown,*.md}]
indent_style = space
ij_smart_tabs = false
ij_markdown_force_one_space_after_blockquote_symbol = true
ij_markdown_force_one_space_after_header_symbol = true
ij_markdown_force_one_space_after_list_bullet = true
ij_markdown_force_one_space_between_words = true
ij_markdown_format_tables = true
ij_markdown_insert_quote_arrows_on_wrap = true
ij_markdown_keep_indents_on_empty_lines = false
ij_markdown_keep_line_breaks_inside_text_blocks = true
ij_markdown_max_lines_around_block_elements = 1
ij_markdown_max_lines_around_header = 1
ij_markdown_max_lines_between_paragraphs = 1
ij_markdown_min_lines_around_block_elements = 1
ij_markdown_min_lines_around_header = 1
ij_markdown_min_lines_between_paragraphs = 1
ij_markdown_wrap_text_if_long = true
ij_markdown_wrap_text_inside_blockquotes = true

[{*.py,*.pyw}]
ij_python_add_indent_inside_injections = false
ij_python_align_collections_and_comprehensions = true
ij_python_align_multiline_imports = false
ij_python_align_multiline_parameters = false
ij_python_align_multiline_parameters_in_calls = false
ij_python_blank_line_at_file_end = true
ij_python_blank_lines_after_imports = 1
ij_python_blank_lines_after_local_imports = 1
ij_python_blank_lines_around_class = 1
ij_python_blank_lines_around_method = 1
ij_python_blank_lines_around_top_level_classes_functions = 1
ij_python_blank_lines_before_first_method = 1
ij_python_call_parameters_new_line_after_left_paren = false
ij_python_call_parameters_right_paren_on_new_line = false
ij_python_call_parameters_wrap = off
ij_python_dict_alignment = 0
ij_python_dict_new_line_after_left_brace = false
ij_python_dict_new_line_before_right_brace = false
ij_python_dict_wrapping = normal
ij_python_format_injected_fragments = true
ij_python_from_import_new_line_after_left_parenthesis = false
ij_python_from_import_new_line_before_right_parenthesis = false
ij_python_from_import_parentheses_force_if_multiline = true
ij_python_from_import_trailing_comma_if_multiline = false
ij_python_from_import_wrapping = off
ij_python_hang_closing_brackets = false
ij_python_keep_blank_lines_in_code = 0
ij_python_keep_blank_lines_in_declarations = 0
ij_python_keep_indents_on_empty_lines = true
ij_python_keep_line_breaks = false
ij_python_list_new_line_after_left_bracket = false
ij_python_list_new_line_before_right_bracket = false
ij_python_list_wrapping = normal
ij_python_method_parameters_new_line_after_left_paren = false
ij_python_method_parameters_right_paren_on_new_line = false
ij_python_method_parameters_wrap = off
ij_python_new_line_after_colon = true
ij_python_new_line_after_colon_multi_clause = true
ij_python_optimize_imports_always_split_from_imports = false
ij_python_optimize_imports_case_insensitive_order = false
ij_python_optimize_imports_join_from_imports_with_same_source = false
ij_python_optimize_imports_sort_by_type_first = true
ij_python_optimize_imports_sort_imports = true
ij_python_optimize_imports_sort_names_in_from_imports = false
ij_python_set_new_line_after_left_brace = false
ij_python_set_new_line_before_right_brace = false
ij_python_set_wrapping = normal
ij_python_space_after_comma = true
ij_python_space_after_number_sign = true
ij_python_space_after_py_colon = true
ij_python_space_before_backslash = true
ij_python_space_before_comma = false
ij_python_space_before_for_semicolon = false
ij_python_space_before_lbracket = false
ij_python_space_before_method_call_parentheses = false
ij_python_space_before_method_parentheses = false
ij_python_space_before_number_sign = true
ij_python_space_before_py_colon = false
ij_python_space_within_empty_method_call_parentheses = true
ij_python_space_within_empty_method_parentheses = true
ij_python_spaces_around_additive_operators = true
ij_python_spaces_around_assignment_operators = true
ij_python_spaces_around_bitwise_operators = true
ij_python_spaces_around_eq_in_keyword_argument = false
ij_python_spaces_around_eq_in_named_parameter = false
ij_python_spaces_around_equality_operators = true
ij_python_spaces_around_multiplicative_operators = true
ij_python_spaces_around_power_operator = true
ij_python_spaces_around_relational_operators = true
ij_python_spaces_around_shift_operators = true
ij_python_spaces_within_braces = true
ij_python_spaces_within_brackets = true
ij_python_spaces_within_method_call_parentheses = true
ij_python_spaces_within_method_parentheses = true
ij_python_tuple_new_line_after_left_parenthesis = false
ij_python_tuple_new_line_before_right_parenthesis = false
ij_python_tuple_wrapping = normal
ij_python_use_continuation_indent_for_arguments = false
ij_python_use_continuation_indent_for_collection_and_comprehensions = true
ij_python_use_continuation_indent_for_parameters = true
ij_python_use_trailing_comma_in_arguments_list = false
ij_python_use_trailing_comma_in_collections = false
ij_python_use_trailing_comma_in_parameter_list = false
ij_python_wrap_long_lines = true

[{*.toml,Cargo.lock,Cargo.toml.orig,Gopkg.lock,Pipfile,pdm.lock,poetry.lock,pyproject.toml,uv.lock}]
indent_style = space
ij_smart_tabs = false
ij_toml_keep_indents_on_empty_lines = false

[{*.yaml,*.yml,dbt_project.yml,environment.yaml,environment.yml}]
indent_size = 2
ij_yaml_align_values_properties = do_not_align
ij_yaml_autoinsert_sequence_marker = true
ij_yaml_block_mapping_on_new_line = false
ij_yaml_indent_sequence_value = true
ij_yaml_keep_indents_on_empty_lines = false
ij_yaml_keep_line_breaks = true
ij_yaml_line_comment_add_space = false
ij_yaml_line_comment_add_space_on_reformat = false
ij_yaml_line_comment_at_first_column = true
ij_yaml_sequence_on_new_line = false
ij_yaml_space_before_colon = false
ij_yaml_spaces_within_braces = true
ij_yaml_spaces_within_brackets = true


```
