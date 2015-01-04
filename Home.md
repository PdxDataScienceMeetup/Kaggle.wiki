If I did this right, I just created a wiki that will be attached to Zeke's script.  The script doesn't include code to read in a dataset, but it assumes that a dataset will be stored in td.  One example script to read things in would be:  
`
     train.column.types <- c('integer',   # PassengerId  
                         'factor',    # Survived   
                         'factor',    # Pclass  
                         'character', # Name  
                         'factor',    # Sex  
                         'numeric',   # Age  
                         'integer',   # SibSp  
                         'integer',   # Parch  
                         'character', # Ticket  
                         'numeric',   # Fare  
                         'character', # Cabin  
                         'factor'     # Embarked  
     )  
     trainData <- read.csv("train.csv", header=TRUE, colClasses=train.column.types, na.strings=c("NA", "") )  
     trainData -> td  
`