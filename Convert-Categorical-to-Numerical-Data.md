#RDD to DataFrame
```python
 processedData = transformedData.\
        toDF(['temp1', 'temp2','temp3','speed1','speed2','speed3','direction1','direction2','direction3',\
              'mode1','mode2','mode3','weather','speed','direction','mode','temp'])
```

#List the names of each categorical feature
```python
categoricalFeatures = ['direction1','direction2','direction3','mode1','mode2','mode3']
```

#Index and Encode
```python
def indexAndEncode(processedData,features):
    encodedFinal = processedData
    for feature in features:
        
        stringIndexer = StringIndexer(inputCol=feature, outputCol=feature+"Index")
        model = stringIndexer.fit(encodedFinal) # Input data-frame is the cleaned one from above
        indexed = model.transform(encodedFinal)
        encoder = OneHotEncoder(dropLast=False, inputCol=feature+"Index", outputCol=feature+"Vec")
        encodedFinal = encoder.transform(indexed)
    return encodedFinal
```

#Parse Row OneHot Regression
```python
def parseRowOneHotRegression(line):
    features = np.concatenate((np.array([line.temp1, line.temp2, line.temp3,
                                        line.speed1, line.speed2, line.speed3, line.weather]), 
                                        line.direction1Vec.toArray(), line.direction2Vec.toArray(), line.direction3Vec.toArray(),
                                        line.mode1Vec.toArray(), line.mode2Vec.toArray(), line.mode3Vec.toArray()), axis=0)
    labPt = LabeledPoint(line.temp, features)
    return  labPt
```
