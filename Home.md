Welcome to the OMPEval wiki!

## Performance comparison of 7 card poker hand evaluators

The following tests were run on Intel 3770k @4.28Ghz using a single thread. Results are in millions of evaluations per second. Three different benchmarks were run:

**Seq**: Sequential evaluation (aka enumeration) performance. 

**Rand**: Evaluation from a pregenerated array of random hands (7 x uint8_t per hand).

**Rand2**: Evaluation from an array of random Hand objects.

<p>
<table>
<tr>
    <th/>
    <th colspan="3">TDM-GCC 5.1 64bit<br>(-O3 -msse4.2)</th>
    <th colspan="3">TDM-GCC 5.1 32bit<br>(-O3)</th>
    <th colspan="3">MSVC2013 64bit<br>(/O2 /GS- /Oy /GL)</th>
</tr>
<tr>
    <td/>
    <th>Seq</th><th>Rand</th><th>Rand2</th>
    <th>Seq</th><th>Rand</th><th>Rand2</th>
    <th>Seq</th><th>Rand</th><th>Rand2</th>
</tr>
<tr>
    <td><a href="https://github.com/zekyll/OMPEval">OMPEval</a></td>
    <td>771</td><td><b>237</b></td><td>392</td>
    <td>491</td><td>92</td><td>421</td>
    <td>664</td><td><b>227</b></td><td>361</td>
</tr>
<tr>
    <td>OMPEval7 (*) </td>
    <td>780</td><td><b>256</b></td><td>471</td>
    <td>492</td><td>91</td><td>417</td>
    <td>662</td><td><b>246</b></td><td>433</td>
</tr>
<tr>
    <td><a href="https://github.com/kennethshackleton/SKPokerEval">SKPokerEval</a></td>
    <td>223</td><td>146</td><td></td>
    <td>134</td><td><b>99</b></td><td></td>    
    <td>204</td><td>148</td><td></td>    
</tr>
<tr>
    <td><a href="https://github.com/tangentforks/TwoPlusTwoHandEvaluator">2+2 Evaluator</a></td>
    <td><b>1588</b></td><td>19</td><td>(**)</td>
    <td><b>1122</b></td><td>19</td><td></td>
    <td><b>1544</b></td><td>19</td><td></td>
</tr>
<tr>
    <td><a href="https://github.com/ashelly/ACE_eval">ACE (decompr.)</a></td>
    <td>80</td><td>43</td><td>87</td>
    <td>75</td><td>38</td><td>62</td>
    <td>69</td><td>39</td><td>72</td>
</tr>
<tr>
    <td><a href="http://www.stevebrecher.com/Software/software.html">HoldemShowdown</a></td>
    <td>93</td><td>41</td><td>68</td>
    <td>(***)</td><td></td><td></td>
    <td>81</td><td>42</td><td>63</td>
</tr>
<tr>
    <td><a href="http://gna.org/projects/pokersource/">PokerSource</a></td>
    <td>134</td><td>77</td><td>103</td>
    <td>(***)</td><td></td><td></td>
    <td>118</td><td>79</td><td>102</td>
</tr>
<tr>
    <td><a href="https://github.com/andrewprock/pokerstove">PokerStove</a></td>
    <td>58</td><td>27</td><td>70</td>
    <td>50</td><td>21</td><td>57</td>
    <td>92</td><td>69</td><td>87</td>
</tr>
<tr>
    <td><a href="http://www.paulsenzee.com/2007/01/7.html">Senzee 7 card</a></td>
    <td>31</td><td>21</td><td>32</td>
    <td>29</td><td>13</td><td>23</td>
    <td>24</td><td>20</td><td>27</td>
</tr>
</table>

(*) Compiled with lookup table that has no support for hands smaller than 7 cards.

(**) For 2+2 evaluator this benchmark is a bit meaningless because after 7 cards the partial "Hand object" becomes the final rank, so there's no work to be done.

(***) It is probably possible to build these but there are some linking problems with TDMGCC5.1.