# Problem

You want to compute the GC content at the third codon position of several protein-coding sequences already aligned. You also want to evaluate the GC-content variability of each sequence.

# Solution

This is a simple problem that will help you to explore the VectorSiteContainer class of the bpp-seq library.
You can assess the variance of the GC-content using a bootstrap analysis. You have to bootstrap the whole matrix at once and store the GC content of each sequence in a matrix.
Finally, you can print a summary of your analysis, for example, the mean and standard deviation of the bootstrapped GC content distribution.

This code works with bio++ version 2.1.0.

```C++
#include <Bpp/Seq/Alphabet/DNA.h>
#include <Bpp/Seq/Container/VectorSiteContainer.h>
#include <Bpp/Seq/Sequence.h>
#include <Bpp/Seq/GeneticCode/StandardGeneticCode.h>
#include <Bpp/Seq/SequenceTools.h>
#include <Bpp/Seq/CodonSiteTools.h>
#include <Bpp/Seq/Container/VectorSequenceContainer.h>
#include <Bpp/Seq/Container/SiteContainerTools.h>
#include <Bpp/Seq/Io/Fasta.h>
#include <Bpp/Seq/Io/Phylip.h>

#include <Bpp/Utils/AttributesTools.h>
#include <Bpp/Numeric/VectorTools.h>

#include <unistd.h>
#include <cstdlib>
#include <cmath>
#include <iostream>

using namespace std;
using namespace bpp;

int main (int argc, char* argv[]){
	
string nameSeq = "lysozymeLarge.fasta";
Fasta Fst;
 
auto alpha = std::make_shared<DNA>();
auto seqCont = std::shared_ptr<VectorSequenceContainer>(Fst.readSequences(nameSeq , alpha.get()));
auto sequences = std::make_shared<VectorSiteContainer>( *seqCont);
auto vs3pos = std::make_shared<VectorSiteContainer>(sequences->getSequencesNames(),sequences->getAlphabet());
 
auto numberSites = seqCont->getSequence(0).size();
 
if((numberSites % 3) != 0){
  throw Exception("Sequence size is not a multiple of three!!!");
}
 
/** select third codon position **/
int compt = 0;
for(unsigned int i = 0; i < numberSites; i++){
  compt++;
  if(compt == 3){
    compt = 0;
    const Site site = sequences->getSite(i);
    vs3pos->addSite(site);
  }
}
 
/** bootstrap the sites **/
size_t numBoot = 1000;
auto numSP = sequences->getNumberOfSequences();
 
LinearMatrix<double> bootGC(numBoot, numSP);
for(unsigned int i = 0; i < numBoot; i++){
  ApplicationTools::displayGauge(i, numBoot, '=', "Bootstrap : ");
 
  /** Bootstrap the whole matrix at once **/
  auto  BootSites=dynamic_cast<VectorSiteContainer*>(SiteContainerTools::bootstrapSites(* vs3pos));
  BootSites->reindexSites();
 
  for(unsigned int j = 0; j < numSP; j++){
    const Sequence & seq = BootSites->getSequence(j);
    bootGC(i, j) = SequenceTools::getGCContent(seq);
  }
 
}

cout << endl;
for(unsigned int j = 0; j < numSP; j++){
  vector<double> GC;
  for(unsigned int i = 0; i < bootGC.getNumberOfRows(); i++){
    GC.push_back(bootGC(i, j));
  }
  const Sequence & seq = seqCont->getSequence(j);
  double meanGC = VectorTools::mean<double, double>(GC);
  double sdGC   = VectorTools::sd<double, double>(GC);
  cout << seq.getName() << "  " << meanGC << "  " << sdGC << endl;
}  
 
return 0;
}
```