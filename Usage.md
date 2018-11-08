### Sample server ###
The following example script can be found [here](https://github.com/Dyalog/JSONServer/blob/master/Demos/Server.demo)
```APL
  ]load Source/JSONServer
  srv←⎕NEW JSONServer
  )ns Zodiac
#.Zodiac
  ]load Sample/* -target=Zodiac
  srv.CodeLocation←#.Zodiac
  srv.Port←8080
  srv.Start
2018/11/08 @ 10:52:22 - JSONServer started on port 8080
2018/11/08 @ 10:52:22 - Serving code in #.Zodiac
2018/11/08 @ 10:52:22 - Click http://localhost:8080 to access web interface
0     
```
##### Try using the ```Reverse``` function:
![](https://raw.githubusercontent.com/Dyalog/JSONServer/master/Documentation/Images/Zodiac1.png | width="50")
<img src="https://raw.githubusercontent.com/Dyalog/JSONServer/master/Documentation/Images/Zodiac1.png" width=60%>
##### Try using the ```GetSign``` function:
##### Try using the ```GetSignObject``` function:
