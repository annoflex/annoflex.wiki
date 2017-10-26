The simplest example of an AnnoFlex-based scanner is the following Hello World example. It shows you how a scanner is structured in principle and should give you an impression how AnnoFlex works:

    /**
     * This is a simple scanner written with AnnoFlex.
     */
    public class MyScanner {
        
        /** @expr "Hello World" */ String createToken() { return "Hello World"; }
        
        //%%LEX-MAIN-START%%
        
        // This is the code area into which the code is generated.
        
        //%%LEX-MAIN-END%%
    }


For a more detailed introduction to AnnoFlex have a look at the tutorial scanners. They can be found in the examples folder in the repository. Further information about AnnoFlex can be found in the manual which is located in the root directory of the repository. The following links take you to the tutorial and the manual:

Tutorial: https://github.com/annoflex/annoflex/tree/master/examples  
Manual: https://github.com/annoflex/annoflex/blob/master/manual.pdf