




设计目标
Js可以灵活更新对事件监听的处理逻辑

注册大数据js模
注入时机RenderFrameObserver::runScriptAtScriptContextAvailable
Window添加window.srafUtil.event属性

RenderFrameObserver::runScriptAtScriptContextAvailable
{
+js_buf+= "Object.defineProperty(Window.prototype,'srafUtil',{value:{},enumerable: false});window.srafUtil.sys={};window.srafUtil.event={};";
+      render_frame()->ExecuteJavaScript(base::UTF8ToUTF16(js_buf));
+    content::BdSysExt::Install(frame);
+    content::BdEventExt::Install(frame);
}

BdEventExt cpp模块
Install到js上下文中

+void BdEventExt::Install(blink::WebLocalFrame* frame) {
+  gframe = frame;
+  v8::Isolate* isolate = blink::mainThreadIsolate();
+  v8::HandleScope handle_scope(isolate);
+  v8::Handle<v8::Context> context = frame->mainWorldScriptContext();
+  v8::Context::Scope context_scope(context);
+
+v8::Handle<v8::Object> srafUtil = v8::Handle<v8::Object>::Cast(context->Global()->Get(v8::String::NewFromUtf8(isolate, "srafUtil")));
+
+v8::Handle<v8::Object> util_event = v8::Handle<v8::Object>::Cast(srafUtil->Get(v8::String::NewFromUtf8(isolate, "event")));
util_event->SetAccessor(gin::StringToSymbol(isolate, "io"), propGetter, propSetter);
+}

保存js设置的事件监听回调函数
Map <函数名，回调函数>
+static std::vector<v8::Persistent<v8::Function, v8::CopyablePersistentTraits<v8::Function> > > v;
+

BdEventExt::Install 设置属性get、set函数，以便js设置回调函数，并保存在cpp map中：
+static void propSetter(v8::Local<v8::String> name,
+                    v8::Local<v8::Value> value,
+                    const v8::PropertyCallbackInfo<void>& info) {
+  LOG(INFO)<<__func__;
+}

Webkit client 在特定事情下通过BdEventExt::onBlinkEvent通知js

+void BdEventExt::onBlinkEvent(const std::string type,const std::string eventName,
+    v8::Handle<v8::Value> node){

+  v8::Persistent<v8::Function, v8::CopyablePersistentTraits<v8::Function> > vcb = v.back();//TODO 根据函数名从map中查callback
+  v8::Local<v8::Function> scb =
+      v8::Local<v8::Function>::New(blink::mainThreadIsolate(), vcb);
+
+  scb->Call(context->Global(),argc,argv);
+
+  LOG(ERROR)<<__func__<< " 1 c called js";


+}


Webkit 调用 js事件回调函数

+void WebkitClientImpl::onBlinkEvent(const std::string type,const std::string eventName,blink::Node* node,v8::Local<v8::Context> context){
+  v8::Local<v8::Value> v = toV8(node,context->Global(),context->GetIsolate());
+  BdEventExt::onBlinkEvent(type,eventName,v);
+}



浏览器加载服务器大数据js模块
浏览器启动时，加载服务器端js模块，
Js模块灵活注册浏览器提供的各种事件，灵活更新















