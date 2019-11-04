# 关于覆写object类中的toString(),equals()和HashCode()方法的作用和意义___介恒
---------------------------------------------------------------------------
 ## toString()方法
---------------------------------------
   **在创建每个类时这个类会自动默认继承Object类，而在Object类中提供有一个toString()方法,**
**其在Object中用来获取实例化对象的内存地址数值，其定义如下：**

```
public String toString(){
getClass().getName() + '@' + Integer.toHexString(hashCode());
}
```

    **此时的toString方法利用相应的反射机制和对象编码获取了一个对象信息，所以当子类不覆写**
**toString()类方法时toString()方法会返回“类名称@7dld7fff"类似的信息，而在实际编程中这样的结**
**果看起来有点复杂，而我们大多时候需要的是一个对象属性的信息，这就要求我们在实际创建对象时覆写**
**Object父类中的toString方法!**

   **覆写的代码如下:**

```
public String toString(){
     return "属性1" + this.成员 + "、属性2" + this.成员2 + .....；
}
```
------------------------------------------------------
## equals()方法
      在Object类中存在着equals()方法用来进行对象比较(判断两个对象的内容是否完全相同)，而如果没有在创建类
时覆写Object类中的equals()方法，在调用equals()方法时比较的就是两个对象的地址是否相等，其定义如下:
```
public boolean equals(Object obj)  
   {  
       return this == obj;  
   }
```
     所以如果想要判断两个对象的值是否完全相等就必须在类中覆写Object类中的equals()方法,其覆写方法如下：
```
public boolean equals(Object obj)
   {
        if(!(obj instanceof 此类)){
              return false;
        }
        if(obj==null){
              return false;
        }
        if(obj==本类){
              return true;
        }
        
   }
 