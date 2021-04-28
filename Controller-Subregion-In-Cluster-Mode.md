Since 3.5.5, ngrinder can manage agents by dividing them into separate spots under one region by using a subregion.
If you don't know about clustering, Please check [Advanced Clustering Guide](https://github.com/naver/ngrinder/wiki/Advanced-Clustering-Guide).

## 1. How to configure subregions

You can configure subregions by editing `{USER_HOME}/.ngrinder_ex/system-ex.conf` file.

1. Open `system-ex.conf` and set the configuration below.
```
ngrinder.cluster.region=kor

# setting subregions, ',' concatenated manner
ngrinder.cluster.subregion=sub1,sub2
```

2. Run ngrinder controller and check configured subregions
<img src="https://user-images.githubusercontent.com/14273601/116023212-accee200-a686-11eb-8f0c-3dcb0586d1a1.png" width="170" height="320" />

> If you using [easy clustering](https://github.com/naver/ngrinder/wiki/Easy-Clustering-Guide) you can use `-sr` command line option such as `java -jar ngrinder-controller-X.X.war -p 8080 -cm easy -clp 10010 -r kor -sr sub1,sub2 -cp 9001`.

## 2. How to use subregion

Before running the agent, you need to set the subregion to connect to.

1. Open `{USER_HOME}/.ngrinder_agent/agent.conf` and set the configuration below.

```
# agent.conf

...

agent.subregion=sub1
```

2. Run the agent and check whether it is connected to the configured subregion.

<img src="https://user-images.githubusercontent.com/14273601/116025883-78f6bb00-a68c-11eb-88c3-098e7c96f599.png" width="900" height="160" />

> You can use `--sb` or `--subregion` command line option when you running the scripts such as `run_agent.sh -sb sub1`.



