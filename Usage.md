### Sample server ###
```APL
  srv←⎕NEW JSONServer
  )ns Demo
#.Demo
  ]load /path/to/JSONServer/Sample/* -target=Demo
  srv.CodeLocation←#.Demo
  srv.Port←8080
  srv.Start
2018/11/08 @ 10:52:22 - JSONServer started on port 8080
2018/11/08 @ 10:52:22 - Serving code in #.Demo
2018/11/08 @ 10:52:22 - Click http://localhost:8080 to access web interface
0     
```
