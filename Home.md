I was working on a project where I needed to check all possible variable combinations and the frequencies of each combination. I used a loop to create the column combinations then used arules (association rules package in R) to cleverly change my data frame to transactions for each record; then plotted and checked for frequencies that I needed :) ...enjoy

##I used sample data for building this (only took 10 rows out of combn_test data)

test34=combn_test[1:10,]

##Loop through the columns to create column and value concatinations

for(i in colnames(test[,2:3])) {
  test[,i] = paste0(colnames(test[,i]),"_",test[[i]])  ###it is [[]] with I in it and not red i
}

View(test)

class(test)

testb=as.data.frame(test)

class(testb)

str(testb)

##drop MSISDN

testb[,1]=NULL

install.packages("data.table")

library("data.table")

install.packages("arules")

library(arules)

class(testb)

str(testb)

##change to factor

testc=mutate_if(testb, is.character, as.factor)

##change to a good format to convert to transaction

m <- as.matrix(testc)

l <- lapply(1:nrow(m), FUN = function(i) (m[i, ]))

##change to transactions

tData <- as (l, "transactions") # convert to 'transactions' class

inspect(head(tData, 10))

image(tData)

###check frequent items (support need to be changed as per usecase basis)

frequentItems <- eclat (tData, parameter = list(supp = 0.07, maxlen = 15)) # calculates support for frequent items
inspect(frequentItems)

###graph

itemFrequencyPlot(tData, topN=10, type="absolute", main="Item Frequency") # plot frequent items