# Histogram Exercise
Develop a class Histogram for performing histogram calculations (i.e., counting how 
many values fall in each of a number of intervals). 
The class should satisfy the following requirements:

<ol type="a">
  <li>
      A constructor should be provided that takes a single argument specifying a std::vector of doubles 
    containing the bounds of the histogram bins. The elements of the std::vector must be strictly 
    monotonically increasing. For example, invoking the constructor with the argument
  <div align="center">
      
  ` std::vector<double>{0.0, 3.14, 20.0, 42.42} `

  </div>
    would create a histogram with three bins, corresponding to the intervals [0, 3.14), [3.14, 20), and [20, 42.42).
    All data members should be private.
  </li>
  
  <li> A member function <code>clear</code> should be provided that clears the histogram statistics. </li>
  <li> A member function <code>display</code> should be provided that outputs the contents of the 
    histogram to a given output stream (i.e., std::ostream) in some human-readable format.
  </li>
  
  <li> A member function <code>update</code> should be provided that takes a new data value to be added to 
    the histogram statistics. This function should be able to handle out-of-range data in some appropriate manner. 
  </li>

  <li> The class should not be default constructable (i.e., no default constructor should be provided).
  </li>

  <li> Overload the += operator so that the instruction <code>h1 += 2.0</code> does the equivalent of <code>h1.update(2.0)</code> 
       (so adding 2.0 to one of the bins).  
  </li>

  <li> The class should provide move and copy constructors, and a destructor. </li>
    
</ol>
