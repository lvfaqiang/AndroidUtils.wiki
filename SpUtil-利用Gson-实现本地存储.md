
    import java.lang.reflect.Type;  // Type 类型。

    public class SpUtil extends LvSpUtil {
        public static void setObject(Context context, String key, Object o) {
            Gson go = new Gson();
            String str = go.toJson(o);
            SpUtil.setString(context, key, str);
        }

        public static Object getObject(Context context, String key, Class clazz) {
            Object o = null;
            String str = SpUtils.getString(context, key, "");
            if (!TextUtils.isEmpty(str)) {
                Gson go = new Gson();
                o = go.fromJson(str, clazz);
            }
            return o;
        }

        public static Object getObject(Context context, String key, Type type) {
            Object o = null;
            String str = SpUtils.getString(context, key, "");
            if (!TextUtils.isEmpty(str)) {
                Gson gson = new Gson();
                o = gson.fromJson(str, type);
            }
            return o;
        }
    }

这里最后一个方法是用来获取保存集合，eg:

    List<String> list = new ArrayList();
    ### 存：
    SpUtil.setObject(context , "key", list);
    ### 取：
    (List<String>)SpUtil.getObject(context , "key" , new TypeToken<List<String>>(){}.getType());
    需要强转一下。
    TypeToken 引入的包为： import com.google.gson.reflect.TypeToken;