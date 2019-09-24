Welcome to the BackPropogate wiki!

Features: (Please include a full, comprehensive list of the features of the product)

 bool startTrainFromFile(FString path, bool isRelativePath, int countInputParams,int countOutputParams,TArray<int> hiddenLayer, int countIter = 100000) -- start train data from file suitable:
  a b c d e

 0.3 0.2 0.1 0.6 0.4

 0.1 0.1 0.1 0.3 0.1

 0.2 0.1 0.0 0.3 0.3

 0.1 0.0 0.0 0.1 0.1

 0.1 0.2 0.2 0.5 0.1

 0.4 0.0 0.1 0.5 0.3

 0.0 0.3 0.2 0.5 0.1

 0.2 0.3 0.4 0.9 0.1

	there are: a b c--input; d(a b c) e(a b-c) -- output
bool startTrainFromData(TArray<FInputParams> input, int countInputParams,int countOutputParams,TArray<int> hiddenLayer, int countIter = 100000) -- same startTrainFromFile; start train data from UE editor
 TArray<float> startPredict  (TArray<float>inputTest) -- start regression; input count must be same as input count in train
bool getIsTrained() -- return true if NeuralNetwork end train;
void saveWeight(FString pathWithFile, bool isRelativePath) -- save weight in file
void loadWeight(FString pathWithFile, bool isRelativePath) -- load weight from file
FString showWeight() -- return all weight as FString for each layers