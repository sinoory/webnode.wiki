
1.方案
参考安卓4.0 webkit使用v8
复制安卓perl脚本，修改webkit2 idl文件以适配perl脚本

1.1.复制安卓bindings  perl脚本

1.2.修改pm文件，适配安卓perl格式
Webkit2下idl文件格式与android下有出入，修改perl脚本来适配。

1.2.1.adapte to android script : need in | out for function param

---------------- Source/WebCore/bindings/scripts/IDLParser.pm -----------------
index 927deb9..3870839 100644
@@ -93,6 +93,9 @@ sub Parse
     my $dataAvailable = 0;
 
     # Simple IDL Parser (tm)
+    # wangcui adapte to android script, wrap idl with "module Webcore{}"
+    my @tmpdoc = ("module WebCore {\n",@documentContent,"}\n");
+    @documentContent=@tmpdoc;
     foreach (@documentContent) {
         my $newParseMode = $object->DetermineParseMode($_);
 
@@ -329,7 +332,7 @@ sub ParseInterface
                     my $line = $_;
 
                     $line =~ /$IDLStructure::interfaceParameterSelector/;
-                    my $paramDirection = $1;
+                    my $paramDirection = $1||"in"; #wangcui adapte to android script : need in | out for function param
                     my $paramExtendedAttributes = (defined($2) ? $2 : " "); chop($paramExtendedAttributes);
                     my $paramType = (defined($3) ? $3 : die("Parsing error!\nSource:\n$line\n)"));
                     my $paramName = (defined($4) ? $4 : die("Parsing error!\nSource:\n$line\n)"));






1.2.2.    bindings script : correct []interface xxx {} => interface[]xxx{} like android

----------------- Source/WebCore/bindings/scripts/IDLParser.pm -----------------
index 1a51e47..6a0e85f 100644
@@ -93,8 +93,26 @@ sub Parse
     my $dataAvailable = 0;
 
     # Simple IDL Parser (tm)
+    # wangcui dapte to android format: []interface xxx {} => interface [] xxx {} ,about 600 idls
+    my @tmpdoc = (@documentContent);
+    my $td=join("",@tmpdoc);
+    $td=~s/\n/SEPLINE/g;
+    $td=~/(\]\s*interface\s*)/;
+    my $isInterface=0;
+    if(defined($1)){
+        $isInterface=1;
+        $td=~s/\]\s*interface\s*/\] /;
+    }
+    $td=~s/SEPLINE/\n/g;
+    my @tmpda=split(/\n/,$td);
+    if($isInterface==1){
+        #print "correct interface\n";
+        $tmpda[0]="interface ".$tmpda[0];
+    }
+    #print "dbg td=" . join("",@tmpda) . "\n";
     # wangcui adapte to android script, wrap idl with "module Webcore{}"
-    my @tmpdoc = ("module WebCore {\n",@documentContent,"}\n");
+    @tmpdoc = ("module WebCore {\n",@tmpda,"}\n");


1.2.3.Perl脚本插入v8头文件
------------- Source/WebCore/bindings/scripts/CodeGeneratorV8.pm --------------
index edf7391..d1a8519 100644
@@ -130,7 +130,9 @@ sub AddIncludesForType
     # reorganization, we won't need these special cases.
     if (!$codeGenerator->IsPrimitiveType($type) and !$codeGenerator->IsStringType($type) and !$codeGenerator->AvoidInclusionOfType($type) and $type ne "Date") {
         # default, include the same named file
-        $implIncludes{GetV8HeaderName(${type})} = 1;
+        if($type ne ""){ #CMP_ERROR_UNCLEAR empty
+            $implIncludes{GetV8HeaderName(${type})} = 1;
+        }
 
         if ($type =~ /SVGPathSeg/) {
             $joinedName = $type;
@@ -2969,8 +2971,10 @@ sub JSValueToNative
         # return NULL.
         return "V8${type}::HasInstance($value) ? V8${type}::toNative(v8::Handle<v8::Object>::Cast($value)) : 0";
     } else {
-        $implIncludes{"V8$type.h"} = 1;
-
+        if($type eq  ""){ #CMP_ERROR_UNCLEAR why empty type
+            return "V8${type}::HasInstance($value) ? V8${type}::toNative(v8::Handle<v8::Object>::Cast($value)) : 0";
+        }
+        $implIncludes{"V8$type.h"} = 1; 
         # Perform type checks on the parameter, if it is expected Node type,

1.3.从安卓复制v8源文件，修改编译错误
Source/ThirdParty/v8/ and Source/WebCore/bindings/v8/ from android4.0

d168a9a877db80767c4671318854206fea699be3

Source/WebCore/bindings/ScriptControllerBase.cpp
DOMWrapperWorld.cpp  ScriptController.cpp
ScriptEventListener.cpp   ScriptObject.cpp 
V8Binding.cpp  V8DOMWrapper.cpp


1.4.删除webcore中对JSC引擎的调用


1.5.编译错误

1.5.1.接口有差异、wtf指针有差异

-------------- Source/WebCore/bindings/v8/V8DOMWindowShell.cpp ---------------
+#include "V8IsolatedContext.h"
@@ -177,7 +178,7 @@ bool V8DOMWindowShell::isContextInitialized()
 void V8DOMWindowShell::disposeContextHandles()
 {
     if (!m_context.IsEmpty()) {
-        m_frame->loader()->client()->didDestroyScriptContextForFrame();
+        m_frame->loader().client().didDestroyScriptContextForFrame();
         m_context.Dispose();


------------------ Source/WebCore/bindings/v8/ScriptState.cpp ------------------
@@ -97,7 +97,7 @@ void ScriptState::weakReferenceCallback(v8::Persistent<v8::Value> object, void*
 ScriptState* mainWorldScriptState(Frame* frame)
 {
     v8::HandleScope handleScope;
-    V8Proxy* proxy = frame->script()->proxy();
+    V8Proxy* proxy = frame->script().proxy();


------------------- Source/WebCore/bindings/v8/V8Proxy.cpp --------------------
+#include "Console.h"
+#include "MainFrame.h"
@@ -140,7 +142,7 @@ bool AllowAllocation::m_current = false;
 static void addMessageToConsole(Page* page, const String& message, const String& sourceID, unsigned lineNumber)
 {
     ASSERT(page);
-    Console* console = page->mainFrame()->domWindow()->console();
+    Console* console = (Console*)(page->mainFrame().domWindow()->console());



1.5.2.Webkit2使用v8接口

----------------------- Source/WebCore/dom/Document.cpp -----------------------
-#include "JSLazyEventListener.h"
+//#include "JSLazyEventListener.h"
+#include "ScriptEventListener.h"
@@ -3755,7 +3755,8 @@ void Document::setWindowAttributeEventListener(const AtomicString& eventType, co
{

-    setWindowAttributeEventListener(eventType, JSLazyEventListener::createForDOMWindow(*m_frame, attributeName, attributeValue));
+    Attribute ab(attributeName,attributeValue);
+    setWindowAttributeEventListener(eventType, createAttributeEventListener(m_frame, &ab));


--------------------- Source/WebCore/dom/NodeIterator.cpp ---------------------
-PassRefPtr<Node> NodeIterator::nextNode(JSC::ExecState* state, ExceptionCode& ec)
+PassRefPtr<Node> NodeIterator::nextNode(ScriptState* state, ExceptionCode& ec)
 {


1.6.Crash

    crash : in ./BrowserApp/data/error.html for src=stock gtk-refresh

---------------------- Source/BrowserApp/data/error.html ----------------------
index 6f4bc34..b296acb 100755
@@ -109,7 +109,6 @@ form {
             </div>
             <form method="GET" action="{uri}" id="button">
                 <button type="submit" onclick="location.reload(); return false;" {autofocus}>
-                    <img style="{hide-button-images}" src="stock://gtk-refresh"/>
                     <span>{tryagain}</span>
                 </button>
             </form>




------------------- Source/WebCore/bindings/v8/V8Binding.cpp -------------------
index 3ea0e42..61ce8ea 100644
@@ -52,23 +52,35 @@ namespace WebCore {
 class WebCoreStringResource : public v8::String::ExternalStringResource {
 public:
     explicit WebCoreStringResource(const String& string)
-        : m_plainString(string)
     {
 #ifndef NDEBUG
         m_threadId = WTF::currentThread();
 #endif
         ASSERT(!string.isNull());
+        //wangcui convert 8bit to 16bit for js
+        if(string.is8Bit()){
+            m_plainString=String::make16BitFrom8BitSource(string.characters8(),
+                    string.length());
+        }else{
+            m_plainString=string;
+        }