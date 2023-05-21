Add [Aar file](asset/editor-debug.aar) in libs then add it to gradle.
```
implementation files('libs/editor-debug.aar')
```
In xml
```xml
<editor.tsd.widget.CodeEditorLayout
         android:layout_height="match_parent"
         android:layout_width="match_parent"
         app:codeEditor="SoraCodeEditor"
         app:setCode="This is my first text"
         android:id="@+id/editor" />
```
Or 
```xml
<editor.tsd.widget.CodeEditorLayout
         android:layout_height="match_parent"
         android:layout_width="match_parent"
         app:codeEditor="AceCodeEditor"
         app:setCode="This is my first text"
         android:id="@+id/editor" />
```
NOTE: If ```app:codeEditor``` then AceCodeEditor will be used as default.

In Java get Code Editor from layout.
```java
CodeEditorLayout codeEditor = findViewById(R.id.editor);
```
Set editor type programically.
```java
codeEditor.setEditor(int Editor);
```
You can use `CodeEditorLayout.AceCodeEditor` and `CodeEditorLayout.SoraCodeEditor` as parameter.

Set code programically in java.
```java
codeEditor.setCode(String code);
```
Get Code from editor
```java
String code = codeEditor.getCode();
```