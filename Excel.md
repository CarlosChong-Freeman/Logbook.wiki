# VLOOKUP
    =VLOOKUP(查閱值, transform 查閱範圍, float 在查閱範圍中第幾欄, Bool range_lookup)


# REPT
    =REPT(string text, int number_times)

# REPLACE
<img width="617" alt="Screenshot 2022-09-14 at 19 30 44" src="https://user-images.githubusercontent.com/103558923/190142567-652d4587-231d-456f-a7aa-a0b279b33ec7.png">

    =REPLACE(A1,2,1,"b")

# RANK

<img width="537" alt="Screenshot 2022-09-20 at 08 43 37" src="https://user-images.githubusercontent.com/103558923/191143051-ee075bc7-e104-47d4-9922-f931fcc6e73a.png">

## 重覆名次不跳過
    =SUMPRODUCT((A$2:A$11<A2)*(1/COUNTIF(A$2:A$11,A$2:A$11)))+1

SUMPRODUCT用法: 
https://github.com/CarlosChong-Freeman/Logbook/wiki/Excel/_edit#sumproduct

出處：https://isvincent.pixnet.net/blog/post/30657298-excel-重覆名次不跳過

# SUMPRODUCT
_返回對應範圍或陣列之產品的總和_

![](https://support.content.office.net/zh-tw/media/1acbe524-c074-46da-9707-ef3f8ffb84ba.jpg)


# STDEV
_根據樣本來估算標準差。 標準差是用來衡量值與平均值 (平均數) 之間的離散程度。_

# STDEV.S
_標準差是用來衡量值與平均值 (平均數) 之間的離散程度。_
![image](https://user-images.githubusercontent.com/103558923/192233463-5a81ea68-9fe1-4cc2-a273-74585e2988c0.gif)