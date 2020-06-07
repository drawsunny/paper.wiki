# VAR
先区分一下几个类似的模型：  
  
**联立方程模型（Simultaneous Equation Models，SEM）**  
* 联立方程模型主要用于解决自变量内生性问题，需要以经济理论为基础，如供求模型  
  
**结构方程模型（Structural Equation Modeling，SEM）**    
* 结构方程模型主要用于解决潜变量问题，SEM=因子分析+路径分析，适合大样本分析（最好＞200），在社科领域运用较广  
* 因子分析（Factor Analysis，FA）类似主成分分析（Principal Component Analysis，PCA），而且因子分析还要求新变量具有实际意义；  
* 路径分析（path analysis）是回归分析（regression analysis）的升级版，考虑了自变量间的相互联系；  
  
**向量自回归模型（Vector Auto regression，VAR）**  
* VAR主要用于分析变量间关系或预测，要求数据平稳或协整；  
* 如果模型中不仅存在滞后影响，还存在同期影响，则应构建SVAR（Blanchard and Quah，1990）；
* 从方程形式来看，SVAR和VAR的区别就在于因变量向量前多了一个矩阵A，也就是说，VAR是矩阵A为单位阵的特殊SVAR。矩阵A可逆时，可以把SVAR调整成VAR的形式，然后通过VAR的方法进行计算；
* 和联立方程模型一样，SVAR也存在识别问题，一般而言，为使模型可识别，规定矩阵A为下三角矩阵； 
## VAR的脉冲响应（impulse response）
* 脉冲响应函数描述的是VAR模型中的一个内生变量的冲击给其他内生变量所带来的影响，但会受到变量顺序的影响；
* Pesaran和Shin（1998）所提出的广义脉冲响应函数解决了这个问题，可以不考虑变量排序问题而得出唯一的脉冲响应函数曲线；
## VRA的方差分解（variance decomposition)
* 方差分解（Sim，1980）通过分析每一个结构冲击对内生变量变化的贡献度，来评价不同结构冲击的重要性，从而反映其他变量对某一变量变动的贡献度；  
## TVP-VAR（Time Varying Parameter Vector Autoregression）

### 参考
1. [知乎《浅谈主成分分析与因子分析》](https://zhuanlan.zhihu.com/p/37755749)
2. [博客《结构方程模型（SEM）简介》](http://blog.sciencenet.cn/blog-3406804-1212295.html)
3. [公众号《VAR宏观计量模型演进与发展，无方向确认推断更好》](https://mp.weixin.qq.com/s?__biz=MjM5OTMwODM1Mw==&mid=2448053262&idx=1&sn=e48c12c573c4335cc1d4a98d89e03bb6&chksm=b3238920845400363cf850f8fb9c2ebdc164d9f2aca7583d2e167d9ffb21cac1c3d3cfdddad1&scene=21#wechat_redirect)
4. [公众号《TVP-VAR时变参数VAR系列文献和估计程序》](https://mp.weixin.qq.com/s?__biz=MjM5OTMwODM1Mw==&mid=2448068618&idx=1&sn=aed1320903905ed77c5bacb98bc45e64&chksm=b3234d248454c4327926344f7cb680c84de072443afa8189c42342c5cf4377786116bad08626&scene=21#wechat_redirect)
5. Sims C. Macroeconomics and Reality[J]. Econometrica, 1980, 48(1): 1–48.
6. Pesaran H H, Shin Y. Generalized impulse response analysis in linear multivariate models[J]. Economics Letters, 1998, 62(1): 85–90.
7. Blanchard O. J. and Quah D., 1990, The Dynamic Effects of Aggregate Demand and Supply Disturbances[J], The American Economic Review, 79(4), 655～673.
8. [百度文库《结构向量自回归(SVAR)模型》](https://wenku.baidu.com/view/e901ccbd1a37f111f1855b77.html)
9. [CSDN《向量自回归模型》及其R语言实现](https://blog.csdn.net/imliao/article/details/80352158)
10. [知乎《Variance Decomposition of Forecast Errors》](https://zhuanlan.zhihu.com/p/45926423)
11. [知乎《Impulse Response Function for VARs》](https://zhuanlan.zhihu.com/p/32479242)翻译自[Impulse-Response Functions for VARs](https://www.alexchinco.com/impulse-response-functions-for-vars/)