Welcome to the - wiki!
# 解析城市json数据
`private void initJsonData() {
http = new FinalHttp();
AjaxParams params = new AjaxParams();
http.post("http://nwdapp.2591314.com/index.php?a=zone2", params, new AjaxCallBack<String>() {
@Override
public void onSuccess(String s) {
super.onSuccess(s);
            try {

mJsonObj = new JSONObject(s);

String str = mJsonObj.getString("city");

JSONArray jsonArray = new JSONArray(str);

mProvinceDatas = new String[jsonArray.length()];
                for (int i = 0; i < jsonArray.length(); i++) {

                    JSONObject jsonP = (JSONObject) jsonArray.get(i);

String province = jsonP.getString("NAME");

mProvinceDatas[i] = province;

Log.i("Tag", "省份:" + mProvinceDatas.length);

String strCity = jsonP.getString("child");

JSONArray jsonArray1 = new JSONArray(strCity);

mCitiesDatas = new String[jsonArray1.length()];
                    for (int j = 0; j < jsonArray1.length(); j++) {
                        JSONObject jsonC = (JSONObject) jsonArray1.get(j);

String city = jsonC.getString("NAME");

mCitiesDatas[j] = city;

Log.i("Tag", "市区:" + mCitiesDatas.length);
}

mCitisDatasMap.put(province, mCitiesDatas);
}

            } catch (Exception e) {
                e.printStackTrace();
}
//mJsonObj = null;
}
    });

}`

# 2.


