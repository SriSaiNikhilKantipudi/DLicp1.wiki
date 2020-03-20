                                                          DeepLearning ICP1
SRI SAI NIKHIL KANTIPUDI(10)

1.Use the use case in the class:

a.Add moreDense layersto the existing code and check howthe accuracy changes.

We changed the layers to 21

![](https://github.com/SriSaiNikhilKantipudi/DLicp1/blob/master/Screenshot%20(90).png)

Final accuracy after adding more layers


![](https://github.com/SriSaiNikhilKantipudi/DLicp1/blob/master/Screenshot%20(91).png)

2.Change the data source to Breast Cancerdataset * available in the source folder and make required changes

3.Normalize the data before feeding the data to the model and check how the normalization change your accuracy (code given below).

fromsklearn.preprocessing 

importStandardScalersc =StandardScaler()

4.Try new different optimizers and report the accuracyfor each one.


Label encoder is used to change non numeric data to numeric data

![](https://github.com/SriSaiNikhilKantipudi/DLicp1/blob/master/Screenshot%20(92).png)

Changing the optimizer results in different accuracy


![](https://github.com/SriSaiNikhilKantipudi/DLicp1/blob/master/Screenshot%20(93).png)