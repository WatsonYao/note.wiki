[Tutorial How To Use Android Support Annotations Library](http://robusttechhouse.com/tutorial-how-to-use-android-support-annotations-library/)

[博客](http://www.flysnow.org/2015/08/13/android-tech-docs-support-annotations.html)

Parceler 使用  
```
Parcelable wrapped = Parcels.wrap(new Example("Andy", 42));
To dereference the @Parcel, just call the Parcels.unwrap() method:
```
  
```
Example example = Parcels.unwrap(wrapped);
example.getName(); // Andy
example.getAge(); // 42
```
  
```
Bundle bundle = new Bundle();
bundle.putParcelable("example", Parcels.wrap(example));
And dereferenced in the onCreate() method:
```
  
```
Example example = Parcels.unwrap(getIntent().getParcelableExtra("example"));
```
  
```  
@Parcel
public class Example {
    String name;
    int age;

    public Example(){ /*Required empty bean constructor*/ }

    public Example(int age, String name) {
        this.age = age;
        this.name = name;
    }

    public String getName() { return name; }

    public int getAge() { return age; }
}
```
  
```
@Parcel(Serialization.BEAN)
public class Example {
    private String name;
    private int age;

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
}
```  
  
```
@Parcel(Serialization.BEAN)
public class Example {
    private final String name;
    private final int age;

    @ParcelConstructor
    public Example(int age, String name) {
        this.age = age;
        this.name = name;
    }

    public String getName() { return name; }

    public int getAge() { return age; }
}
```



