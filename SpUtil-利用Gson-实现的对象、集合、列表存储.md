### 使用的时候要在 app 的 build 文件中引入 gson 包。

保存数据使用方法：

    LvSpUtil.setT(String key, T t) 方法， 参数 T 为要保存的数据。支持所有类型。

获取数据方法：

    LvSpUtil.getT("key", T.class); // 获取单个实体对象（包括所有基本类型）
    LvSpUtil.getT(String key, new TypeToken<T>(){}); //，参数 T 为最终要返回的对象类型，获取相关集合类型，可获取 List, Map,以及单个实体对象
    
以上存取方法也可用于存储单个对象。
    
eg:

    List<String> list = new ArrayList<String>();
    存：
    LvSpUtil.setT("key" ,list)// list 可以是基本类型，单个对象，各类集合。

    取：
    LvSpUtil.getT("key", new TypeToken<List<String>>(){}); // 方式1
    
    LvSpUtil.getList("key" , String.class);// 方式2, 当前方法只适用获取 List<T> 类型(不宜有集合类型参数)
    注意： getList 方法可能会因为 Gson 版本差异而抛出异常，所以如果此方法出现异常，则使用 方式1 进行调用。

至于 LvSpUtil 中的其他基本数据类型存储,就直接调用相关方法，这里不多做介绍。