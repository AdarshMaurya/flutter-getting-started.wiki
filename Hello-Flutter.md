### Welcome
Now is an incredible time to be a mobile developer. Smartphones, tablets, and smart watches have become an important part of our lives, and Android and iOS keep getting better and adding new features at each new release. Great new frameworks help developers build apps faster and more reliably, and Flutter is, of course, one of those frameworks. 

I'm really glad to have the chance to show you the basics of Flutter, which I hope you'll agree with me by the end of this tutorial, is an incredible tool. Here's what we'll do during this tutorial. In this chapter, we'll introduce Flutter in the context of mobile development and see how it can help you build your next great app. You'll also write your first hello world app and we'll try to make it a bit more interesting than simply writing hello world on a screen. 

The next chapter is all about widgets. They are the main building blocks in Flutter. You'll see some of the most common widgets that are used in Flutter and how you can build complex user interfaces by using widgets hierarchically. 

Then we'll talk about state in Flutter apps. Maintaining state is a challenge that every mobile app must face and stateful widgets will help us with that. This is how we'll achieve interactivity. 

After that, we'll write our first real world app. We'll pass data through screens and read and write data from a database. 

Finally, you'll get a brief introduction to gestures and animations, which can help your app really stand out from your competitors. 

By the end of this tutorial, you'll have a solid understanding of how Flutter works and how you can use it to build great apps. Before moving to our hello world app, there are a few questions to answer and the first one is why Flutter?

### Why Flutter?

We could write hundreds of pages on the different ways to develop for mobile platforms. To make it really brief and simplifying a great deal, you have three major ways to develop for mobile, native, hybrid, and web. 

### Native

Native means that you use the native official tools, and today, that means Android Studio with Java, Kotlin coding for Android and XCode with Swift of Objective-C for iOS. 

Android Studio and XCode with their supported languages are both great tools, tried and tested. They get new features as soon as they are available. They build fast and efficient apps using all the device capabilities natively, but they share one major disadvantage. 

If you want to build an app for both iOS and Android, you need to create and maintain two apps, one for each platform, and you need to know at least two languages. 

At the other end of the spectrum, you have web apps. You access them from a browser and web apps lets you share the same code for both mobile and web development. This is great for developers who use HTML, CSS, and JavaScript. Only one code for any system, easy to use, easy to implement with one major flow. You cannot reach the device more advanced features and the user may feel your app isn't really an app. It's just a website really in the form of an app. Even if there are tools to overcome some, but not all of the limitations right now. 

And there's a third way. Tools like Xamarin, Cordova, Ionic, Reactive Native, just to name a few, those are called hybrid. Each of them has some advantages and disadvantages, but all these frameworks make you build your apps with a single code base for mobile. 

They generally use some form of JavaScript, except for Xamarin that uses C#.The problem with most of them is they need a bridge between your code and the mobile operating system and some of them have performances that are well below the level of native apps. Not only that, but in some cases, the complexity of using several third-party libraries and components with their compatibility issues can make the developer life a nightmare. Believe me when I say that I've been there. 

Where does Flutter fall then? In the hybrid category with a couple of features that Google believes can make the difference. 

The first one is that Flutter compiles to native for excellent performance. Actually, Flutter has two different compilation models. **Just-in-time** compilation where code is recompiled in real time allowing hard reload. This means that when we develop, we see the changes in real time with no need to recompile. You write the code and you see the results immediately on your device or emulator. Then you have **ahead of time** compilation. Code is compiled to native arm code for great performance on any device. This is what you'll use when you're ready for production. 

Flutter has been created to give developers a fast development framework, and to users, a great engaging and fast experience. And of course, you'll have a single code base for both iOS and Android. Another difference from other hybrid frameworks is that with Flutter you don't have bridges between your code and the device and this is another feature that can make Flutter stand out from some of its competitors. 

Actually, Flutter is a very young framework. It was announced at Google I/O in May 2017 with an alpha toolkit and at Google I/O 2018, the third beta was announced. So now, according to Google, Flutter is ready for production apps and this is the version we'll be using in this tutorial. 

Even if it's production ready, there may be some major changes in the future. In case this happens, I'd keep the tutorial and the code updated on GitHub. Have a look at the link below to get to the project page. 

When you develop for Flutter, use a language called `Dart`. It's a strongly-typed object-oriented programming language developed by Google. If you don't know Dart, don't worry. If you are familiar with C#, or Java, or Swift, or TypeScript, or even JavaScript, you'll have no problems at all with Dart. 

You'll see that it's intuitive and easy to learn. And even though this is not a `Dart` tutorial, you'll get enough elements to get started with Dart as well. 

So what do you need to know before starting this tutorial? Well you need to know any object-oriented programming language. If you understand variables, control flow, inheritance, classes, and objects, you're good to go. And what do you need to have? 

You can use a Windows PC, a Mac, or a Linux box as we'll be using Visual Studio Code, which is open source and compatible with all three operating systems. You'll also need an Android device. If you are on a Mac, you can also choose an iOS device or you can use an emulator. I'll give you the links on how to install those in the next lesson. For the examples and demos during the tutorial, I'll be using the Windows PC with an Android emulator, but feel free to use your favorite configuration. 

Also, if you want to use Android Studio or IntelliJ IDEA instead of Visual Studio Code, you can definitely do that, even though some shortcuts will be different. Okay. Let's do part of the installation together next.

### Installing Flutter

We'll now see how to install Flutter on a PC. The process for a Mac or Linux is very similar. In this tutorial, we'll be using Visual Studio Code, which is one of the supported editors in Flutter. This is because it's lightweight fast, easy to set up, and chances are you might have used it for other projects before. If you already use Android Studio or IntelliJ IDEA, you're welcome to use one of those as well, just make sure the version you are using supports Flutter and you installed the required plugins. You'll find the installation guide at the link you see[here](https://flutter.io/docs/get-started/editor). Actually, you could use any text editor combined with a Flutter command-line tools or CLI, but your life will be much easier if you use the plugins that are available for Visual Studio Code, Android Studio, or IntelliJ IDEA as you get code completion and debug features. 

At this point, you should have an Android device available or an iOS device if you are on a Mac. Alternatively, you can install an emulator or simulator. Whatever setup you'll choose, there is one thing you'll need to do in any case, installing the Flutter SDK. You can find it at the address you see on the link [here](https://flutter.io/docs/get-started/install). 

This is the official Flutter website, and there, you'll also find the official guide, several demos and tutorials, and almost everything else related to Flutter. Now just click on the Get Started button and then choose your operating system. Then follow the instructions you find there. The page you see when you installed your own project may be slightly different, but it's a very straightforward process, so I leave it to you to complete the SDK installation on your machine. Just pause the video now, and when you're finished,we'll install Visual Studio Code and its plugins. If you'll follow me with Visual Studio Code, let's see how to install and test that everything's working. What we'll do here is install VsCode, install the Flutter plugin that also includes start, and test that everything is working fine. Let's get to the link you see on the slide. And click on the operating system we are using. As I'm using Windows, I'll select that. We'll save the installation file and execute it as soon as the download process has finished. If you already have Visual Studio Code, make sure you update to the last version. The installation process is really straightforward, so we'll just follow the installation wizard until the end. Just make sure you leave the PATH option selected as this will simplify your life in the future. Once we have finished installing Visual Studio Code, one setting I suggest you check is the automatic saving. This is very useful, especially with hot reload. If this setting is on, you never have to save your files anymore. They get saved in real time while you type, great time saver for me. If you have a fairly powerful machine, this will go smoothly. But if you notice that Visual Studio Code is slowing down your system, then just put this off, but remember to save your files manually. 

Okay, let's install the Flutter plugin. From the Extension Manager, let's type dart and press Enter. The first result should be the Dart code extension. Let's click install and after a few seconds, we'll be ready to use Flutter on Visual Studio Code. Remember to restart the editor and we are ready to go. It's that easy. Now let's press `Ctrl+Shift+P` or `Cmd+Shift+P` on a Mac to see the command pullout. You can also press View command pullout. From there, type doctor, and select the Flutter: Run Flutter Doctor action. Then review the output in the Output pane for any issues. So if everything went okay, in the output section, we can see that everything worked.

### Hello World!

We are now ready to create our first tab. You have two choices when creating a new project. You can do it from the command line or directly from the editor. For this app, we'll do it from Visual Studio Code.

1. Open the Command pull out. You can do that with `Ctrl+Shift+P` or `Cmd+Shift+P` on a Mac, type flutter in the box, then select the Flutter: New Project command, and press Enter. You now need to enter the project's name. Let's type hello_flutter. The rule for naming apps is lowercase with underscores. Try to create an app with uppercase and you'll see an error. Then select a project location. I create a new hello_flutter folder for our project. After choosing the folder, our project will be created. You'll see that you are inside the lib, main.dart file. This is where we'll write all our code. Let's remove the widget_test.dart file in the test folder. We won't need it in this project. 

Then let's get back to the main.dart file and delete all the code we find here.
```dart
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(
        // This is the theme of your application.
        //
        // Try running your application with "flutter run". You'll see the
        // application has a blue toolbar. Then, without quitting the app, try
        // changing the primarySwatch below to Colors.green and then invoke
        // "hot reload" (press "r" in the console where you ran "flutter run",
        // or simply save your changes to "hot reload" in a Flutter IDE).
        // Notice that the counter didn't reset back to zero; the application
        // is not restarted.
        primarySwatch: Colors.blue,
      ),
      home: MyHomePage(title: 'Flutter Demo Home Page'),
    );
  }
}

class MyHomePage extends StatefulWidget {
  MyHomePage({Key key, this.title}) : super(key: key);

  // This widget is the home page of your application. It is stateful, meaning
  // that it has a State object (defined below) that contains fields that affect
  // how it looks.

  // This class is the configuration for the state. It holds the values (in this
  // case the title) provided by the parent (in this case the App widget) and
  // used by the build method of the State. Fields in a Widget subclass are
  // always marked "final".

  final String title;

  @override
  _MyHomePageState createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {
  int _counter = 0;

  void _incrementCounter() {
    setState(() {
      // This call to setState tells the Flutter framework that something has
      // changed in this State, which causes it to rerun the build method below
      // so that the display can reflect the updated values. If we changed
      // _counter without calling setState(), then the build method would not be
      // called again, and so nothing would appear to happen.
      _counter++;
    });
  }

  @override
  Widget build(BuildContext context) {
    // This method is rerun every time setState is called, for instance as done
    // by the _incrementCounter method above.
    //
    // The Flutter framework has been optimized to make rerunning build methods
    // fast, so that you can just rebuild anything that needs updating rather
    // than having to individually change instances of widgets.
    return Scaffold(
      appBar: AppBar(
        // Here we take the value from the MyHomePage object that was created by
        // the App.build method, and use it to set our appbar title.
        title: Text(widget.title),
      ),
      body: Center(
        // Center is a layout widget. It takes a single child and positions it
        // in the middle of the parent.
        child: Column(
          // Column is also layout widget. It takes a list of children and
          // arranges them vertically. By default, it sizes itself to fit its
          // children horizontally, and tries to be as tall as its parent.
          //
          // Invoke "debug painting" (press "p" in the console, choose the
          // "Toggle Debug Paint" action from the Flutter Inspector in Android
          // Studio, or the "Toggle Debug Paint" command in Visual Studio Code)
          // to see the wireframe for each widget.
          //
          // Column has various properties to control how it sizes itself and
          // how it positions its children. Here we use mainAxisAlignment to
          // center the children vertically; the main axis here is the vertical
          // axis because Columns are vertical (the cross axis would be
          // horizontal).
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            Text(
              'You have pushed the button this many times:',
            ),
            Text(
              '$_counter',
              style: Theme.of(context).textTheme.display1,
            ),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _incrementCounter,
        tooltip: 'Increment',
        child: Icon(Icons.add),
      ), // This trailing comma makes auto-formatting nicer for build methods.
    );
  }
}

```
We'll be writing our hello_flutter app from scratch. 

First, we need to import the `material.dart package`. 
So we'll just type `import package:flutter/material.dart`. This package contains widgets that implement material design. Material design is a design language developed by Google and it contains several widgets that we'll use now and in the following chapters. A package is simply a library of functions. The library we are importing contains widgets, and in particular, material widgets. 

Next, we'll create a method called `main`. This is the entry point of a Flutter app. Inside here, we'll call `runApp()`. The runApp method inflates a widget and attaches it to the screen, which basically means that runApp will show on the screen the widget we put inside the method. 

`Center()` is a container widget that centers its content onto the screen. So whatever you put inside the center widget will be centered both horizontally and vertically. 

`child` is a property that allows us to nest widgets inside other widgets. Text is simply a text box. For the text of our text widget, let's type "Hello Flutter". Notice that we need to specify a textDirection. Ltr means left to right. So in this case, we use the child property of the center widget to put a text widget in the center of the screen. 
```dart
import 'package:flutter/material.dart';

void main(){
  runApp(
    Center(child: Text(
      "Hello Flutter!",
      textDirection: TextDirection.ltr,
    ), )
  );
}
```
Congratulations. You have written your first hello world app. Let's run this and see how it looks. 

Remember to connect your device or open your emulator or simulator before running this code. So let's get to Debug, and from there, click on the open launch.json button. 

```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Flutter",
            "request": "launch",
            "type": "dart"
        }
    ]
}
```
You'll need to do this only the first time. Then let's click on the Start Debugging button. And as you can see, our app shows a new screen. Okay, let's briefly recap what you should remember from this first hello world app. 

1. The `main` method is the entry point of your Flutter app. It's from here that you call the `runApp()` method to show a widget on the screen of your device. Everything in Flutter is a widget, so `Center` and `Text` are widgets. The Center widget centers another widget both horizontally and vertically and Text writes some text. Remember to specify a text direction when you use text and ltr means left to right. The new keyword is now optional in Flutter. 

Now let's face it, this is isn't the most beautiful app you have ever seen, right. Well the good news is that we can make our user interface a bit better very simply and that's what we'll do in the next lesson.