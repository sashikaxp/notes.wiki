## Resource cleaning - Java 7 and above
### try-with-resources

```Java
       static String readFirstLineFromFile(String path) throws IOException {
	    try (FileReader fr = new FileReader(path);
	         BufferedReader br = new BufferedReader(fr)) {
	        return br.readLine();
	    }
	}	
```

For our own implementations involving i/o etc we can implement Closable interface and do the resource cleaning there, so that implementation can be used in `try-with-resources`

### Closable interface

```Java
class Demo implements Closeable {
    void show() { System.out.println("inside show"); }
    public void close()
    {
        System.out.println("Closing and resource cleaning code");
    }
}
```
then this can be used in `try-with-resources`

```Java
try (Demo d = new Demo(); Demo1 d1 = new Demo1()) {
   int x = 10 / 0;
   d.show();
} catch (ArithmeticException e) {
  System.out.println(e);
}
```