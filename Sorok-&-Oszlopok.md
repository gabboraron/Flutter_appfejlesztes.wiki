# [Sorok](https://api.flutter.dev/flutter/widgets/Row-class.html) és [oszlopok](https://api.flutter.dev/flutter/widgets/Column-class.html) a [`SafeArea`](https://api.flutter.dev/flutter/widgets/SafeArea-class.html)-n belül
## Ajánlott irodalom
> - https://medium.com/flutter-community/flutter-layout-cheat-sheet-5363348d037e
----
# Sorok

Az alábbi kód használja a sorokat, [`appBar`](https://api.flutter.dev/flutter/material/AppBar-class.html)ral és [`floatingActionButton`](https://api.flutter.dev/flutter/material/FloatingActionButton-class.html)nel:
```Flutter
import 'package:flutter/material.dart';

void main() {
  runApp(
    MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: SafeArea(
        child: Scaffold(
          backgroundColor: Colors.teal,
          appBar: AppBar(
            backgroundColor: Colors.deepOrangeAccent,
            title: Center(
              child: Text('DEMO'),
            ),
          ),
          body:
            Column(
              crossAxisAlignment: CrossAxisAlignment.stretch,
              children: <Widget>[
                Container(
                  child: Text("alma"),
                  color: Colors.cyan,
                ),
                Container(
                  child: Text("fa"),
                  color: Colors.amber,
                  width: 30,
                ),
                Container(
                  width: 30,
                ),
                Container(
                  child: Text("JEEEEEEEEE"),
                  color: Colors.redAccent,
                  width: 70,
                ),

              ],
            ),
          floatingActionButton: FloatingActionButton(
            child: Icon(Icons.favorite_border),
            backgroundColor: Colors.deepOrange,
          ),
        ),
      ),
    );
  }
}
```

----

# Oszlopok

Az alábbi kód négy oszlopot tesz ki egymás mellé, amiből a harmadik nem látszik:
```Flutter
import 'package:flutter/material.dart';

void main() {
  runApp(
    MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: SafeArea(
        child: Scaffold(
          backgroundColor: Colors.teal,
          body:
            Row(
              crossAxisAlignment: CrossAxisAlignment.stretch,
              children: <Widget>[
                Container(
                  child: Text("alma"),
                  color: Colors.cyan,
                ),
                Container(
                  child: Text("fa"),
                  color: Colors.amber,
                  width: 30,
                ),
                Container(
                  width: 30,
                ),
                Container(
                  child: Text("JEEEEEEEEE"),
                  color: Colors.redAccent,
                  width: 70,
                ),

              ],
            ),
        ),
      ),
    );
  }
}
```
Természetesen ebben az esetben is használhatóak a megszokott elemek (pl:[`appBar`](https://api.flutter.dev/flutter/material/AppBar-class.html),[`floatingActionButton`](https://api.flutter.dev/flutter/material/FloatingActionButton-class.html)), csak vigyázni kell, hogy a [`Scaffold`](https://api.flutter.dev/flutter/material/Scaffold-class.html)-on belül legyenek:
```Flutter
import 'package:flutter/material.dart';

void main() {
  runApp(
    MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: SafeArea(
        child: Scaffold(
          backgroundColor: Colors.teal,
          appBar: AppBar(
            backgroundColor: Colors.deepOrangeAccent,
            title: Center(
              child: Text('DEMO'),
            ),
          ),
          body:
            Row(
              crossAxisAlignment: CrossAxisAlignment.stretch,
              children: <Widget>[
                Container(
                  child: Text("alma"),
                  color: Colors.cyan,
                ),
                Container(
                  child: Text("fa"),
                  color: Colors.amber,
                  width: 30,
                ),
                Container(
                  width: 30,
                ),
                Container(
                  child: Text("JEEEEEEEEE"),
                  color: Colors.redAccent,
                  width: 70,
                ),

              ],
            ),
          floatingActionButton: FloatingActionButton(
            child: Icon(Icons.favorite_border),
            backgroundColor: Colors.deepOrange,
          ),
        ),
      ),
    );
  }
}
```