### 使用的时候要在 app 的 build 文件中引入 gson 包。

保存列表，集合时：

    LvSpUtil.setT(Context context, String key, T t) 方法， 参数 T 为要保存的数据。

获取列表，集合时：

    LvSpUtil.getT(Context context, String key, T t) 方法，参数 T 为最终要返回的对象。
    
以上存取方法也可用于存储单个对象。
    
eg:

    List<String> list = new ArrayList<String>();
    存：
    LvSpUtil.setT(context ,"key" ,list)// list 可以是集合，对象，列表。

    取：
    LvSpUtil.getT(context ,"key", new ArrayList());// new ArrayList() 可换其他集合或对象 如 new HashMap<String,String>()

至于 LvSpUtil 中的其他数据类型存储,就直接调用相关方法，这里不多做介绍。