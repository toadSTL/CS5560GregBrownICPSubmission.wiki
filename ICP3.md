# <Subject, Predicate, Object> Triplets and Synonyms from Abstracts of PubMed Articles #
### Links ###

[Output Text Files](https://github.com/toadSTL/CS5560GregBrownICPSubmission/tree/master/ICP3/Tutorial%203%20Source%20Code/SparkOpenIE_WordNET_LDA/data)

[Folders with updated code](https://github.com/toadSTL/CS5560GregBrownICPSubmission/tree/master/ICP3/Tutorial%203%20Source%20Code/SparkOpenIE_WordNET_LDA/src/main/scala)

### Objective ###

After downloading and extracting the abstracts of 10 pub med articles extract <subject, predicate, object> triplets (or more accurately <sub, pred, obj, score> quadruplets) for each sentence of each abstract and synonyms for each word of each abstract using modify and use SparkOpenIE.scala and WordNetSpark.scala respectively.

### Approach ###

For convenience I modified the XMLReaderforAbstracts4.java program from Retrieve_Abstract project to output the retrieved abstracts to separate .txt documents with each sentence on a new line.  I achieved this somewhat inelegantly in two steps.  The first was to add a for loop and modify the file accessing process so that when the abstract is read from the .xml file it is immediately written into a temporary .txt file.
```java
for (int i = 1; i < 11; i++) {
			try {

				File file = new File("new_data_breast_cancer/abstracts/" + (i) + ".xml");
				PrintWriter writer = new PrintWriter("new_data_breast_cancer/abstracts/temp" + (i) + ".txt", "UTF-8");
				...
								...
									for (int t1 = 0; t1 < fstNmElmntLst.getLength(); t1++) {
										Element abstrElement = (Element) abstract2.item(t1);
										NodeList fstNm = abstrElement.getChildNodes();
										writer.println((((Node) fstNm.item(0)).getNodeValue())); //ADDED

									}
								}
							}
							writer.close();
						}
					}

				}

			} catch (...){
                            ...
			}
		}
```
Then we open each of those tempi.txt files one by one and read the one line, split it into sentences, and print each sentence on a new line of the i.txt file.  I did a bit of formatting so lines don't begin with spaces and each line ends with one period, but I don't think it was necessary.

```Java
for (int i = 1; i < 11; i++) {
			FileReader fr = null;
			BufferedReader br = null;
			PrintWriter writer = null;
			try {
				//br = new BufferedReader(new FileReader(FILENAME));
				fr = new FileReader("new_data_breast_cancer/abstracts/temp" + (i) + ".txt");
				br = new BufferedReader(fr);
				//File file = new File("new_data_breast_cancer/abstracts/" + (i) + ".xml");
				writer = new PrintWriter("new_data_breast_cancer/abstracts/" + (i) + ".txt", "UTF-8");

				String currentLine;

				while ((currentLine = br.readLine()) != null) {
					//System.out.println(currentLine);
					String[] sentences = currentLine.split("\\. ");
					//System.out.println(sentences[0]);
					for(int j = 0; j < sentences.length; j++) {
						if(j == (sentences.length-1)) {
							writer.println(sentences[j]);
						}else {writer.println(sentences[j]+".");}
					}
				}
			} catch (IOException e) {

				e.printStackTrace();

			} finally {

				try {

					if (br != null)
						br.close();

					if (fr != null)
						fr.close();

					if(writer != null)
						writer.close();
			} catch (IOException ex) {

					ex.printStackTrace();

				}

			}
		}

```
This results in a text file like [the following](https://github.com/toadSTL/CS5560GregBrownICPSubmission/blob/master/ICP3/Retrive_abstract/new_data_breast_cancer/abstracts/10.txt):

```text
Management of locally-advanced breast cancer is determined by multiple factors, but in patients without distant metastases often involves neoadjuvant systemic therapy, surgery and radiation.
If the primary tumour remains unresectable following systemic therapy, radiotherapy may be used for tumour shrinkage prior to surgery.
When metastatic disease is present, locoregional radiotherapy is generally reserved for management of tumour-related symptoms.
We reviewed our experience of high-dose radiotherapy for unresected locally-advanced breast cancer.
```

Having our text files in this format makes working with the existing SparkOpenIE.scala more convenient, as it starts out reading lines from the text files and passing them to CoreNLP.returnTriplets() one by one.  I modified by adding a for loop so that it will read each of our text files, 1.txt -> 10.txt, and write the result to triplet1.txt -> triplet10.txt with "\n\n***\n\n" between each sentence to make it easier to see which proposed triplets are for which sentence.
```scala
    var i = 0
    for (i <- 1 to 10)
    {
    val input = sc.textFile("data\\"+i+".txt").map(line => {
      val t = CoreNLP.returnTriplets(line)
      t
    })
    val pw = new PrintWriter(new File("data\\triplet" + i + ".txt"))
    pw.write(input.collect().mkString("\n\n***\n\n"))
    pw.close
    }
```
In the output section I will discuss further what the results of this mean.

Finally I modified WordNetSpark.scala so it following the same idea, i.e. adding a loop to get data from each of the 1.txt -> 10.txt files, separating each word (THANKS for the code to do this in scala!), getting synonyms from the WordNet and printing the resulting word-synonym lines into syn1.txt -> syn10.txt.  Notably I believe I had to import java.io.printwriter into each of these files.

```scala
var i = 0
    for (i <- 1 to 10){

    val data = sc.textFile("data\\" + i + ".txt")

    val dd = data.map(line => {
      val wordnet = new RiWordNet("D:\\WordNet-3.0")
      val wordSet = line.split(" ")

      //used to ensure each word is being considered
      //wordSet.foreach(println)
      val synarr = wordSet.map(word => {
        if (wordnet.exists(word))
          (word, getSynoymns(wordnet, word))
        else
          (word, null)
      })
      synarr
    })
      val pw = new PrintWriter(new File("data\\syn" + i + ".txt"))

    dd.collect().foreach(linesyn => {
      linesyn.foreach(wordssyn => {
        if (wordssyn._2 != null)
          pw.println(wordssyn._1 + ":" + wordssyn._2.mkString(","))
      })
    })
      pw.close
    }
```
Again the output files will be discussed in the output section.

### Input ###

Inputs were entered as urls or file names for each step of this process.  Initially modified the URL from MainRetriveFromIDs1.java to search for "breast cancer diagnosis" and to limit the results to 10.

```java
URL url = new URL("https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=breast%20cancer%20diagnosis&retmax=10");
HttpURLConnection conn = (HttpURLConnection) url.openConnection();
...
```
Generally after that the inputs and outputs have been explained as the file names tempi.txt, i.txt, tripletsi.txt, and syni.txt.

### Output ###

Here we will take the 10th abstract as an example.  Below is the context of 10.txt after Retrieve_Abstracts:
```text
Management of locally-advanced breast cancer is determined by multiple factors, but in patients without distant metastases often involves neoadjuvant systemic therapy, surgery and radiation.
If the primary tumour remains unresectable following systemic therapy, radiotherapy may be used for tumour shrinkage prior to surgery.
When metastatic disease is present, locoregional radiotherapy is generally reserved for management of tumour-related symptoms.
We reviewed our experience of high-dose radiotherapy for unresected locally-advanced breast cancer.
```

Next is the text of triplet10.txt.  As we can see, CoreNLP.returnTriplets() returns no triplets for the first sentence, and very, very many for the third sentence.  But the results are promising for the other three sentences:

```text


***

[(radiotherapy,may,may used,1.0), (radiotherapy,may,may used for tumour shrinkage,1.0), (tumour,remains following,systemic therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior,1.0), (primary tumour,remains following,therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior to surgery,1.0), (tumour,remains following,therapy,1.0), (primary tumour,remains,unresectable,1.0), (primary tumour,remains following,systemic therapy,1.0), (tumour,remains,unresectable,1.0)][(radiotherapy,may,may used,1.0), (radiotherapy,may,may used for tumour shrinkage,1.0), (tumour,remains following,systemic therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior,1.0), (primary tumour,remains following,therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior to surgery,1.0), (tumour,remains following,therapy,1.0), (primary tumour,remains,unresectable,1.0), (primary tumour,remains following,systemic therapy,1.0), (tumour,remains,unresectable,1.0)][(radiotherapy,may,may used,1.0), (radiotherapy,may,may used for tumour shrinkage,1.0), (tumour,remains following,systemic therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior,1.0), (primary tumour,remains following,therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior to surgery,1.0), (tumour,remains following,therapy,1.0), (primary tumour,remains,unresectable,1.0), (primary tumour,remains following,systemic therapy,1.0), (tumour,remains,unresectable,1.0)][(radiotherapy,may,may used,1.0), (radiotherapy,may,may used for tumour shrinkage,1.0), (tumour,remains following,systemic therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior,1.0), (primary tumour,remains following,therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior to surgery,1.0), (tumour,remains following,therapy,1.0), (primary tumour,remains,unresectable,1.0), (primary tumour,remains following,systemic therapy,1.0), (tumour,remains,unresectable,1.0)][(radiotherapy,may,may used,1.0), (radiotherapy,may,may used for tumour shrinkage,1.0), (tumour,remains following,systemic therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior,1.0), (primary tumour,remains following,therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior to surgery,1.0), (tumour,remains following,therapy,1.0), (primary tumour,remains,unresectable,1.0), (primary tumour,remains following,systemic therapy,1.0), (tumour,remains,unresectable,1.0)][(radiotherapy,may,may used,1.0), (radiotherapy,may,may used for tumour shrinkage,1.0), (tumour,remains following,systemic therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior,1.0), (primary tumour,remains following,therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior to surgery,1.0), (tumour,remains following,therapy,1.0), (primary tumour,remains,unresectable,1.0), (primary tumour,remains following,systemic therapy,1.0), (tumour,remains,unresectable,1.0)][(radiotherapy,may,may used,1.0), (radiotherapy,may,may used for tumour shrinkage,1.0), (tumour,remains following,systemic therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior,1.0), (primary tumour,remains following,therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior to surgery,1.0), (tumour,remains following,therapy,1.0), (primary tumour,remains,unresectable,1.0), (primary tumour,remains following,systemic therapy,1.0), (tumour,remains,unresectable,1.0)][(radiotherapy,may,may used,1.0), (radiotherapy,may,may used for tumour shrinkage,1.0), (tumour,remains following,systemic therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior,1.0), (primary tumour,remains following,therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior to surgery,1.0), (tumour,remains following,therapy,1.0), (primary tumour,remains,unresectable,1.0), (primary tumour,remains following,systemic therapy,1.0), (tumour,remains,unresectable,1.0)][(radiotherapy,may,may used,1.0), (radiotherapy,may,may used for tumour shrinkage,1.0), (tumour,remains following,systemic therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior,1.0), (primary tumour,remains following,therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior to surgery,1.0), (tumour,remains following,therapy,1.0), (primary tumour,remains,unresectable,1.0), (primary tumour,remains following,systemic therapy,1.0), (tumour,remains,unresectable,1.0)][(radiotherapy,may,may used,1.0), (radiotherapy,may,may used for tumour shrinkage,1.0), (tumour,remains following,systemic therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior,1.0), (primary tumour,remains following,therapy,1.0), (radiotherapy,may,may used for tumour shrinkage prior to surgery,1.0), (tumour,remains following,therapy,1.0), (primary tumour,remains,unresectable,1.0), (primary tumour,remains following,systemic therapy,1.0), (tumour,remains,unresectable,1.0)]

***

[(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)][(disease,is,present,1.0), (radiotherapy,is,reserved,1.0), (metastatic disease,is,When present,1.0), (radiotherapy,is generally reserved for,management of symptoms,1.0), (locoregional radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is reserved for,management,1.0), (locoregional radiotherapy,is reserved for,management of tumour-related symptoms,1.0), (locoregional radiotherapy,is,reserved,1.0), (radiotherapy,is generally reserved for,management,1.0), (radiotherapy,is,generally reserved,1.0), (radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is reserved for,management,1.0), (disease,is,When present,1.0), (locoregional radiotherapy,is reserved for,management of symptoms,1.0), (locoregional radiotherapy,is generally reserved for,management of symptoms,1.0), (metastatic disease,is,present,1.0), (locoregional radiotherapy,is generally reserved for,management,1.0), (locoregional radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0), (radiotherapy,is generally reserved for,management of tumour-related symptoms,1.0)]

***

[(We,reviewed,our experience,1.0), (We,reviewed,our experience of high-dose radiotherapy,1.0), (We,reviewed,our experience of radiotherapy,1.0)][(We,reviewed,our experience,1.0), (We,reviewed,our experience of high-dose radiotherapy,1.0), (We,reviewed,our experience of radiotherapy,1.0)][(We,reviewed,our experience,1.0), (We,reviewed,our experience of high-dose radiotherapy,1.0), (We,reviewed,our experience of radiotherapy,1.0)]
```
Unfortunately it ranks all the triplets with a score of 1.0, so we don't really get a sense of which triplet is most likely to be correct, but for example for the fourth sentence "(We,reviewed,our experience,1.0)" is probably a good guess at what the triplet should be. Finally, below this are the synonyms for the third sentence of the 10th abstract:

```text
metastatic:
disease:Indian tick fever,Kawasaki disease,Kenya fever,Marseilles fever,Meniere's disease,aeroembolism,ague,air embolism,amyloidosis,animal disease
radiotherapy:Curietherapy,EMDA,HRT,X-ray therapy,actinotherapy,aromatherapy,botanical medicine,chemotherapy,correction,electric healing
generally:broadly,broadly speaking,by and large,in general,in the main,loosely,more often than not,mostly
reserved:aloof,backward,bookable,booked,diffident,distant,engaged,indrawn,inhibited,restrained
management:Curia,acculturation,administration,appeasement,authorisation,authorization,auto limitation,bench,calming,canalisation
```
As we can see it is providing many synonyms, but there are also some words for which it cannot provide synonyms, such as "metastatic", and some words for which it appears not to search for synonyms, such as "when", "is", "Present", and "locoregional".  I check with a print statement though, and am confident that each word is considered.

### Conclusion ###
In broad terms we have done two things.  We have used openIE, from Stanford, through the CoreNLP.returnTriplets() function to generate <sub, pred, obj, score> quadruplets for each sentence by finding appropriate sentence patterns, which as we saw in the lecture is an important and early step in taking a corpus of articles and creating a knowledge base.  By getting accurate triplets, <sub, pred, obj> we can begin to obtain predicates or relations and entities (i.e. subjects and objects).

Secondly we have used WordNet, from Princeton, to search a database for synonyms of each of the words in each of these sentences with the ultimate goals in mind of reducing the number of predicates and having entities represent equivalent things rather than strings of characters.

### References ###

Tutorial ppt for ICP 3