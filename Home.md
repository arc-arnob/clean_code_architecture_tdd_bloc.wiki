Welcome to the clean_code_architecture_tdd_bloc wiki!

```
Stream<int> boatStream() async* { // async generator function
  for(int i = 1; i <=10; i++){
  print("Sent: " + i.toString());
  await Future.delayed(Duration(seconds: 2)); // await helps waiting
  yield i; // Pushes data to stream
  }
}


void main(List<String> args) async {
   Stream<int> stream = boatStream();
  
  stream.listen((recievedData){
    print("Got: " + recievedData.toString());
  });
}
```