## Note

### 屏蔽HTTPS类型的dns请求的出现异常
> 发现淘宝不能正常使用
日志如下
```
[INFO] xx.xx.xx.xx HTTPS | yixiu-abtest.alicdn.com.w.cdngslb.com. | REFUSED 0.000231702s 0
[INFO] xx.xx.xx.xx HTTPS | h-adashx.ut.taobao.com. | REFUSED 0.00023109s 0
[INFO] xx.xx.xx.xx HTTPS | apoll.m.taobao.com. | REFUSED 0.000238165s 0
[INFO] xx.xx.xx.xx HTTPS | zconfig.alibabausercontent.com. | REFUSED 0.000191017s 0
[INFO] xx.xx.xx.xx HTTPS | rhdc-acs.m.taobao.com.gds.alibabadns.com. | REFUSED 0.000192276s 0
...
[INFO] xx.xx.xx.xx HTTPS | mars.jd.com. | REFUSED 0.000287887s 0
[INFO] xx.xx.xx.xx HTTPS | amdc.m.taobao.com. | REFUSED 0.000237887s 0
[INFO] xx.xx.xx.xx HTTPS | trade-acs.m.taobao.com. | REFUSED 0.000274886s 0
...
[INFO] xx.xx.xx.xx HTTPS | ifs.tanx.com. | REFUSED 0.000283998s 0
[INFO] xx.xx.xx.xx HTTPS | g.alicdn.com.danuoyi.alicdn.com. | REFUSED 0.000239109s 0
[INFO] xx.xx.xx.xx HTTPS | log.mmstat.com. | REFUSED 0.000292257s 0
[INFO] xx.xx.xx.xx HTTPS | gm.mmstat.com. | REFUSED 0.000182313s 0
```


***

## Changelog
