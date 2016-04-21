# Introduction
The _dataChest_ is a Python library written for storing and retrieving datasets. It enforces good user habits while remaining flexible enough to deal with data of virtually any type or shape. In this document, I will briefly describe all of the methods this class has to offer. I will then formalize our definitions of 1D and 2D datasets while providing examples of how to enter each of the types that we discuss.

# Overview of functionality
The _dataChest_ has a small number of public methods which can be broken up into three categories: i) Folder Creation and Navigation methods, ii) Dataset methods, and iii) Parameter methods. The Folder Creation and Navigation methods give users basic tools for navigating and creating directories. The Dataset methods allow users to create new datasets, open existing datasets, and fetch stored data. Parameter methods allow users to attach additional information, `parameters', to a dataset. 

Before we begin with any examples of how to use these methods, we must set up two environment variables: **DATA_CHEST_ROOT** and **PYTHONPATH**. The **DATA_CHEST_ROOT** will provide the _dataChest_ with the starting location (root directory) in which all folders and datasets created with the _dataChest_ will be placed. Make sure that this location exists before you attempt to run the Python code examples. The **PYTHONPATH** enviroment variable points to the location of the servers repository where the _dataChest_ is located. By creating this environment variable, you will be able to import the _dataChest_ from any directory. If you are working on a mac, open up terminal and type:
```bash
cd $HOME
ls -a
```
This will list all of the contents within your home directory, including hidden files. You should see a file called ***.bash_profile*** (or ***.profile*** for older macs). Now type
```bash
nano .bash_profile
```
which will open a text editor for modifying this file. Once opened enter the following two lines:
```bash
DATA_CHEST_ROOT=$HOME/Desktop/Data
export DATA_CHEST_ROOT
PYTHONPATH=${PYTHONPATH}:$HOME/Desktop/Repositories/servers/dataChest
export PYTHONPATH
```
After you save these changes, run 
```bash
source .bash_profile
```
to make your changes take effect. Now type
\begin{minted}{bash}
python
\end{minted}
into terminal and instantiate a dataChest object as follows:
\begin{minted}{python}
from dataChest import *
d = dataChest("DataChestTutorial") #sets root for this instance
\end{minted}
The folder ``DataChestTutorial'' need not already exist, it is created automatically if non-existent. From here on I will assume that the \textbf{dataChest} has been imported, the object \textbf{d} above has been instantiated, and each snippet of code has been executed in the order presented. 
\subsection{Folder creation and navigation methods}
\subsubsection{$\textbf{mkdir}()$}
$\textbf{mkdir}()$ allows users to make new directories. Note that $\textbf{mkdir}()$ does not automatically change your working directory when a new directory is created nor would it in Linux/Unix. Let us see how it works:
\begin{minted}{python}
d.mkdir("DummyDirectory") #creates directory if non-existent
\end{minted}
If the directory already exists, the method simply raises an exception.
\subsubsection{$\textbf{ls}()$}
$\textbf{ls}()$ lists the contents, files and folders, of the working directory. Here is how its used:
\begin{minted}{python}
contents = d.ls() # contents = [files, folders]
files = contents[0] # list of all files
folders = contents[1] # list of all folders

print "DummyDirectory" in folders # ==> True
print "NonexistentDirectory" in folders # ==> False

print "contents=", contents # ==> [[],["DummyDirectory"]]
print "files=", files # ==> [] no files created thusfar
print "folders=", folders # ==> ["DummyDirectory"]
\end{minted}
\subsubsection{$\textbf{pwd}()$}
$\textbf{pwd}()$ returns the path of the working directory. This method will be used in the example that follows.
\subsubsection{$\textbf{cd}()$}
$\textbf{cd}()$ is used to change the working directory. Try running this:
\begin{minted}{python}
print "working directory =", d.pwd() # prints working directory
d.cd("DummyDirectory") # move to folder just created
print "working directory =", d.pwd()
d.mkdir("DummySubDirectory") # created within "Dummy Directory"
d.cd("..") # bumps us up 1 directory placing us in root
print "working directory =", d.pwd()
d.cd(["DummyDirectory", "DummySubDirectory"]) # list style input
print "working directory =", d.pwd()
d.cd("") # short-cut for moving us up to root directory
print "working directory =", d.pwd() # root
\end{minted}
Note that the root directory is \texttt{DATA\_CHEST\_ROOT} + ``/'' + ``DataChestTutorial'', not simply \texttt{DATA\_CHEST\_ROOT}. This was done to avoid cluttering the root directory in which all of our datasets will be stored. Also note that $\textbf{cd}()$ accepts string and list style inputs.
\subsection{Dataset methods}
\subsubsection{$\textbf{createDataset}()$}
$\textbf{createDataset}()$ is used to create datasets. It requires users to enter a name for the dataset, independent variable information, and dependent variable information. Here is a quick example of how it is used:
\begin{minted}{python}
d.createDataset("voltageTimeSeries", 
		[("ind1", [1], "float64", "s")], 
		[("dep1", [1], "float64", "V")]
		)
\end{minted}
Lets have a look at the arguments. The first argument ``voltageTimeSeries'' is the name of the dataset. This string must contain valid filename characters only. The second argument [("ind1", [1], "float64", "S")] is a list of independent variable information. If you had multiple independent variables, this list would have multiple tuple entries, one tuple per independent variable. Each tuple contains variable information, in particular a name (\mintinline{python}{"ind1"}), shape (\mintinline{python}{[1]}), type (\mintinline{python}{"float64"}), and units (\mintinline{python}{"s"}). The third argument is the analog of this but for dependent variables. 

While scalar data is very common, it pays to allow for other shapes of data to be stored. For example, suppose you were interested in looking at the dependence of some transmission measurement as a function of gate bias on some device. So you fix a gate bias, take a transmission measurement, then you fix a new gate bias, take a transmission measurement and so on. At the end of the day you have a dataset that is a collection of scalars (the gate biases) and arrays (the transmission waveforms). This type of data could be saved by creating the following dataset:
\begin{minted}{python}
d.createDataset("newDataShape", 
		[("GateBias", [1], "float64", "V"),
		 ("Frequency", [1000], "float64", "Hz")],  
		[("Transmission", [1000], "complex128", "dB")]
		)
\end{minted}
where we now have a shape of \mintinline{python}{[1000]}. This really generalizes our notion of `variables' to something that can take on arbitrary shape. Shapes are then just lists which specify the dimensionality of an N-dimensional array. For example $3\text{x}3$ matrix would have shape \mintinline{python}{[3,3]} where as a 1000 point waveform (1D array) has shape \mintinline{python}{[1000]}. 

The data type specifies the type of data that makes up the elements of these N-dimensional arrays. Acceptable data types are given in the following table:

\begin{table}[ht]
\caption{Data Types}
\centering
\begin{tabular}{c c}
\hline\hline
Data Types & Description\#1 \\ [0.5ex] % inserts table %heading
\hline
\mintinline{python}{"bool_"} &Boolean \\
\mintinline{python}{"int8"}& 8-bit Signed Integer ($-2^7$ to $2^{7}-1$) \\
\mintinline{python}{"int16"}& 16-bit Signed Integer ($-2^{15}$ to $2^{15}-1$) \\
\mintinline{python}{"int32"} & 32-bit Signed Integer ($-2^{31}$ to $2^{31}-1$) \\
\mintinline{python}{"int64"} & 64-bit Signed Integer ($-2^{63}$ to $2^{63}-1$) \\ 
\mintinline{python}{"uint8"} & 8-bit Unsigned integer (0 to $2^{8}-1$) \\ 
\mintinline{python}{"uint16"} & 16-bit Unsigned integer (0 to $2^{16}-1$) \\ 
\mintinline{python}{"uint32"} & 32-bit Unsigned integer (0 to $2^{32}-1$) \\ 
\mintinline{python}{"uint64"} & 64-bit Unsigned integer (0 to $2^{64}-1$) \\ 
\mintinline{python}{"int_"} & Default integer type (normally either \mintinline{python}{"int64"} or \mintinline{python}{"int32})\\ 
\mintinline{python}{"float16"} & Half precision float: sign bit, 5 bits exponent, 10 bits mantissa \\ 
\mintinline{python}{"float32"} & Single precision float: sign bit, 8 bits exponent, 23 bits mantissa \\ 
\mintinline{python}{"float64"} & Double precision float: sign bit, 11 bits exponent, 52 bits mantissa \\ 
\mintinline{python}{"float_"} & Shorthand for \mintinline{python}{"float64"} \\ 
\mintinline{python}{"complex64"} & Complex number, represented by two 32-bit floats \\ 
\mintinline{python}{"complex128"} & Complex number, represented by two 64-bit floats \\ 
\mintinline{python}{"complex_"} & Shorthand for \mintinline{python}{"complex128"} \\ 
\mintinline{python}{"utc_datetime"} & UTC Datetime Float \\ 
\mintinline{python}{"string"} & String\\ 
[1ex]
\hline
\end{tabular}
\label{table:nonlin}
\end{table}

The data type \mintinline{python}{"utc_datetime"} deserves some special attention. UTC, which stands for Coordinated Universal Time, is the primary time standard by which the world regulates clocks and time. Although this may seem like overkill, it was chosen to eliminate any and all ambiguity that may be introduced when it comes to storing datetimes in your datasets. Here is how you generate the current \mintinline{python}{"utc_datetime"}:
\begin{minted}{python}
from dateStamp import * # helper class for dataChest
dStamp = dateStamp() # instantiation
utcFloat = dStamp.utcNowFloat()
print "utcFloat=", utcFloat # ==> current UTC time as a float
\end{minted}
Note this has microsecond timing resolution.

\subsubsection{$\textbf{getDatasetName}()$}
$\textbf{getDatasetName}()$ returns the name of the current dataset.
\begin{minted}{python}
datasetName = d.getDatasetName()
print "datasetName=", datasetName #dateStamp+"_"+"newDataShape.hdf5"
\end{minted}
Note that a dateStamp is appended to the front of the name you provided $\textbf{createDataset}()$ with on your most recent call. This dateStamp plus the name provided to $\textbf{createDataset}()$ make up the actual name of the dataset on disk. This dateStamp makes the filename unique while preserving the chronological order in which the dataset was created with respect to others in the same folder.

\subsubsection{$\textbf{getVariables}()$}
$\textbf{getVariables}()$ returns a list of independent and dependent variables lists as they were given when the dataset was created. Try the following:
\begin{minted}{python}
varsList = d.getVariables()
indepVarsList = varsList[0]
depVarsList = varsList[1]

print indepVarsList # list of independent vars
# ==> [("GateBias", [1], "float64", "s"), 
# ("Frequency", [1000], "float64", "Hz")]
print depVarsList # list of dependent vars
# ==> [("Transmission", [1000], "complex128", "dB")]
\end{minted}
\subsubsection{$\textbf{addData}()$}
$\textbf{addData}()$ is used for adding data to a newly\footnote{Adding data to an old dataset will be discussed with the $\textbf{openDataset}()$ method.} created dataset. Run the following:
\begin{minted}{python}
d.createDataset("someDataset", 
		[("ind1", [1], "float64", "s")], 
		[("dep1", [1], "complex128", "V")]
		)
d.addData([[1.0, 2.0+1j*2.0]]) #add 1 row
d.addData([[2.0, 4.0+1j*4.0],[3.0, 6.0+1j*6.0]]) #add 2 rows
\end{minted}
It is worth noting that only one dataset can be opened per dataChest object, meaning that if you wanted to create and add to multiple datasets at once, each dataset would require its own dataChest object. Here is an example of how to do precisely this:

\begin{minted}{python}
d1 = dataChest("ParallelWrites") 
d2 = dataChest("ParallelWrites") 

d1.createDataset("Dataset1", 
		[("LoggerTime", [1], "utc_datetime", "")], 
		[("ColdStageTemp", [1], "float64", "K")]
		)

d2.createDataset("Dataset2", 
		[("time", [1], "float64", "s")], 
		[("voltage", [1], "float64", "V")]
		)
		
d1.addData([[dStamp.utcNowFloat(), 21.2e-3]]) # write to one
d2.addData([[1.0, 2.0]]) # then to the other

d1.addData([[dStamp.utcNowFloat(), 19.4e-3]])  # repeat
d2.addData([[2.0, 4.0]]) 
\end{minted}
\subsubsection{$\textbf{getData}()$}
$\textbf{getData}()$ is used for retrieving data from an open dataset. Whether this dataset was newly created or recently re-opened for inspection is immaterial. Assuming we carried out the example above let's run the following code
\begin{minted}{python}
data = d.getData() #fetch all data from "someDataset"
data # all entries
data[0] # ==> [ 1.+0.j  2.+2.j]
data[1] # ==> [ 2.+0.j  4.+4.j]
data[2] # ==> [ 3.+0.j  6.+6.j]
\end{minted}
There may be situations in which a user wishes to fetch a subset of the available data as opposed to the all or nothing style shown above. The $\textbf{getData}()$ method permits such behavior in a manner similar to how arrays are sliced. Here are some examples:
\begin{minted}{python}
d.getData(0) # first element
d.getData(1) # second element
d.getData(-1) # last element
d.getData(-2) # second to last element
d.getData(None, 2) # equivalent to [:2]
d.getData(1, None) # equivalent to [1:]
\end{minted}
Basically, \mintinline{python}{None} as the first (last) argument plays the role of blank followed by (preceded by) a colon in the usual list slicing syntax.

\subsubsection{$\textbf{openDataset}()$}
$\textbf{openDataset}()$ is used for opening existing, i.e. datasets that were already created and are no longer the current dataset with respect to the dataChest object of interest, take $\textbf{d}$ for example.  Let's run the following:
\begin{minted}{python}
currentDataset = d.getDatasetName() # get current dataset name
print currentDataset
d.createDataset("someName",  # this is now the current dataset
		[("ind1", [1], "float64", "Seconds")], 
		[("dep1", [1], "float64", "Volts")]
		) #create new dataset
print d.getDatasetName() # name differs from currentDataset
d.openDataset(currentDataset) # reopens the previous dataset
print d.getDatasetName() # currentDataset
d.addData([[4.0, 8.0+1j*8.0]]) #raises exception
print d.getData() # prints data from old dataset
\end{minted}
$\textbf{openDataset}()$ does not allow users to use $\textbf{addData}()$ by default. This was done purposefully so that datasets are not unintentionally written to when a user is being sloppy in software. If a user would like to add data\footnote{Parameters can also be added to datasets opened with $\textbf{openDataset}()$ using the same prescription.} to an existing dataset, they must call $\textbf{openDataset}()$ with an optional parameter specifying that they would like modification privileges as follows:
\begin{minted}{python}
currentDataset = d.getDatasetName() #get current dataset name
d.createDataset("someName", # this is now current dataset
		[("ind1", [1], "float64", "Seconds")], 
		[("dep1", [1], "float64", "Volts")]
		) #create new dataset
d.openDataset(currentDataset, modify = True) #write/read access
d.addData([[4.0, 8.0+1j*8.0]]) #add to an old dataset with modify = True
\end{minted}

\subsection{Parameter methods}
\subsubsection{$\textbf{addParameter}()$}
$\textbf{addParameter}()$ is used for appending parameters to the current dataset. Here is how it works:
\begin{minted}{python}
d.addParameter("Who", "Mike Jones") 
d.addParameter("Time", "Goon Time")
d.addParameter("Base Temp", -13.789) #et cetera
\end{minted}
If a user attempts to add a parameter that already exists, this method will throw an exception. If a user would like to overwrite an existing parameter with a new value, even new types are allowed, then they must opt for overwrite privileges using the following syntax:
\begin{minted}{python}
d.addParameter("DummyParam", 11) 
d.addParameter("DummyParam", 14)  #raises an exception
d.addParameter("DummyParam", 13, overwrite = True)
d.addParameter("DummyParam", "blah", overwrite = True)
\end{minted}

\subsubsection{$\textbf{getParameter}()$}
$\textbf{getParameter}()$ is used for retrieving the value of an existing parameter. Here is how it works:
\begin{minted}{python}
print d.getParameter("Who") # ==> "Mike Jones"
print d.getParameter("Time") # ==> "Goon Time"
print d.getParameter("Base Temp") # ==> -13.789
print d.getParameter("DummyParam") # ==> "blah"
\end{minted}

\subsubsection{$\textbf{getParameterList}()$}
$\textbf{getParameterList}()$ is used for retrieving a list of all available parameters. Here is how it works:
\begin{minted}{python}
print d.getParameterList()
\end{minted}