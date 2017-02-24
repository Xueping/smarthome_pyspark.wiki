#List the names of each categorical feature
`categoricalFeatures = ['direction1','direction2','direction3','mode1','mode2','mode3']`

#Index and Encode
`    def indexAndEncode(processedData,features):  
        encodedFinal = processedData  
        for feature in features:  
            stringIndexer = StringIndexer(inputCol=feature, outputCol=feature+"Index")  
        model = stringIndexer.fit(encodedFinal) # Input data-frame is the cleaned one from above  
        indexed = model.transform(encodedFinal)  
        encoder = OneHotEncoder(dropLast=False, inputCol=feature+"Index", outputCol=feature+"Vec")  
        encodedFinal = encoder.transform(indexed)  
    return encodedFinal
`