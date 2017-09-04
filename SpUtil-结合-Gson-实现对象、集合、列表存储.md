### 使用的时候要在 app 的 build 文件中引入 gson 包
(1.1.2版本之后，取消了 LvSpUtil 中 Gson 的依赖)。

```
/**
 * GsonUtil
 *
 * @author lvfq
 * @Github: https://github.com/lvfaqiang
 * @Blog: http://blog.csdn.net/lv_fq
 * @date 2017/9/4 下午10:13
 * @desc :
 */

public class GsonUtil extends LvSpUtil {
    /**
     * 保存对象（所有类型）
     *
     * @param key
     * @param t
     * @param <T>
     */
    public static <T> void setT(String key, T t) {
        setString(key, new Gson().toJson(t));
    }


    /**
     * 获取保存的对象
     *
     * @param key
     * @param tClass
     * @param <T>
     * @return
     */
    public static <T> T getT(String key, Class<T> tClass) {
        T t = null;
        String str = getString(key, "");
        if (!TextUtils.isEmpty(str)) {
            Gson go = new Gson();
            t = go.fromJson(str, tClass);
        }
        return t;
    }

    /**
     * 获取保存的对象,支持所有类型对象。
     * (主要获取集合的时候使用)
     *
     * @param key
     * @param type
     * @return
     */
    public static <T> T getT(String key, TypeToken<T> type) {
        T o = null;
        String str = getString(key, "");
        if (!TextUtils.isEmpty(str)) {
            Gson gson = new Gson();
            o = gson.fromJson(str, type.getType());
        }
        return o;
    }
}
```


保存数据使用方法：

    GsonUtil.setT(String key, T t) 方法， 参数 T 为要保存的数据。支持所有类型。

获取数据方法：

    GsonUtil.getT("key", T.class); // 获取单个实体对象（包括所有基本类型）
    GsonUtil.getT(String key, new TypeToken<T>(){}); //，参数 T 为最终要返回的对象类型，获取相关集合类型，可获取 List, Map,以及单个实体对象
    
以上存取方法也可用于存储单个对象。
    
eg:

    List<String> list = new ArrayList<String>();
    存：
    GsonUtil.setT("key" ,list)// list 可以是基本类型，单个对象，各类集合。

    取：
    GsonUtil.getT("key", new TypeToken<List<String>>(){}); // 方式1
    
    GsonUtil.getList("key" , String.class);// 方式2, 当前方法只适用获取 List<T> 类型(不宜有集合类型参数)
    注意： getList 方法可能会因为 Gson 版本差异而抛出异常，所以如果此方法出现异常，则使用 方式1 进行调用。
