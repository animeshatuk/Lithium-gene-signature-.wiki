Welcome to the Lithium-gene-signature- wiki!

# Install the packages 
library(ggplot2)
library(reshape2)
library(randomForest)

# Read data 

  new_input<-read.table("datb.txt", header=T,sep="\t",row.names=1) 
  new_input[1:5,1:5]
  X<-scale(new_input[,5:ncol(new_input)]) # scale the predictor data 
  y<-as.factor(new_input[,1]) # response data 
