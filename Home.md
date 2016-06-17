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

# 2.获取dataPicker的年月日 星期

`  Calendar cal = Calendar.getInstance();
        cal.setTimeInMillis(System.currentTimeMillis());
        //初始化
        title.setText(getDate(datePicker.getYear(), datePicker.getMonth() + 1, datePicker.getDayOfMonth(), true));

        datePicker.init(cal.get(Calendar.YEAR), cal.get(Calendar.MONTH), cal.get(Calendar.DAY_OF_MONTH), new DatePicker.OnDateChangedListener() {
            @Override
            public void onDateChanged(DatePicker datePicker, int year, int month, int dayOfMonth) {
                String date = getDate(year, month + 1, dayOfMonth, true);

                title.setText(date);
                Log.d("Date", "Year=" + year + " Month=" + (month + 1) + " day=" + dayOfMonth + " date = " + date);
            }
        });`

`  /**
     * 获取日期显示
     * type true
     */
    private String getDate(int year, int month, int dayOfMonth, boolean type) {
        StringBuilder sb = new StringBuilder();
        String date = String.format(Locale.CHINA, "%d-%02d-%02d", year, month, dayOfMonth);
        String weeks = CommonUtils.caculateWeeks(date);
        if (type) {
            return sb.append(date).append(" ").append(weeks).toString();
        } else {
            return date;
        }
    }`

` /**
     * 根据日期计算周几
     *
     * @param strParams
     * @return
     */
    public static String caculateWeeks(String strParams) {
        String[] weeks = {"星期日", "星期一", "星期二", "星期三", "星期四", "星期五", "星期六"};
        int week_index = 0;
        SimpleDateFormat format = new SimpleDateFormat("yyyy-MM-dd", Locale.CHINA);
        Calendar cal = Calendar.getInstance();
        try {
            cal.setTime(format.parse(strParams));
            week_index = cal.get(Calendar.DAY_OF_WEEK) - 1;
            if (week_index < 0) {
                week_index = 0;
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
        return weeks[week_index];
    }`


