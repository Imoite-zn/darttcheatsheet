# Page 1
<!-- STRING INTERPOLATION -->
To put the value of an expression inside a string, use ${expression}. 
If the expression is an identifier, you can omit the {}.

'${3 + 2}'	'5'
in the case above, the curly braces enable the operands to function.

'$myObject'	The value of myObject.toString()

In this case myObject is an identifier which gets converted to a string



<!--SOUND NULL SAFETY  -->

# Nullable variables #


INVALID example:
    int a = null

    // Here we have declared the variable of type int therefore we need to assignn a value to it


VALID:
    int? a = null

    // When we append the ? to the type, we show the variable can be null

Null is the default value for uninitialized variables
    int? a;


# Null-aware operators #

<!-- ??= Assignment Operator -->
 ??=

 This operator assigns a value to the right of an identifier that is intially null.
 
        int? a; // = null

        a ??= 3;
        print(a); // <-- Prints 3.

        a ??= 5;
        print(a); // <-- Still prints 3.


<!-- ?? Operator -->

Another null-aware operator is ??
Returns the expression on its left unless that expression's value is null, in which case it evaluates and returns the expression on its right.

    int? a;

    print(1 ?? 3)  
    // returns 1

    print(a ?? 5)
    // returns 5

    <!-- Example Test -->

String? foo = 'a string';
String? bar; // = null

// Substitute an operator that makes 'a string' be assigned to baz.
String? baz = foo ?? bar;

void updateSomeVars() {
  // Substitute an operator that makes 'a string' be assigned to bar.
  bar ??= 'a string';
}


can be used for input checks
when values are not assigned to initialized variables of type any( I am not invoking ts haahaa)



# Conditional property access #

To guard access to a property or method of an object that might be null, put a question mark (?) before the dot (.):

myObject?.someProperty

Tukiassign ? kwa prefix ya (.) inamaanisha hio method ama property haina shiet. Sasa access ya the appended method ama property haitawezekana juu hakuna value yeyote present

Hii code iko hapa juu ↑↑

(myObject != null) ? myObject.someProperty : null

the fallback (:) value is null

You can chain multiple uses of ?. together in a single expression:

myObject?.someProperty?.someMethod()

<!--
Use Case
 -->
 Hapa ↑↑ naona we can use it to do checks when data or values are missing at a certain point in the chain.

 Otherwise ni same tu:
 The preceding code returns null (and never calls someMethod()) if either myObject or myObject.someProperty is null.

<!-- Excercise -->

String? upperCaseIt(String? str) {
  // TODO: Try conditionally accessing the `toUpperCase` method here.
  
  return str?.toUpperCase();
}


 # COLLECTION LITERALS #

 //List
final aListOfStrings = ['one', 'two', 'three'];

 //Set
final aSetOfStrings = {'one', 'two', 'three'};

 //Map
final aMapOfStringsToInts = {'one': 1, 'two': 2, 'three': 3};


Dart's type inference can assign types to these variables for you. 
In this case, the inferred types are :
    List<String>,           Set<String>,             Map<String, int>.

    Or  you can specify the type yourself:
        final aListOfInts = <int>[];

        final aSetOfInts = <int>{};

        final aMapOfIntToDouble = <int, double>{};


    <!-- 
    Use case (yangu)
     -->
     final  aListofInts = <int> [3, 4, 5, 5, 6, 7]; --> hapa tunaeka values zetu za subscription


<!-- Na hii keyword final --> 
`tunatumia final if we want immutability` 
-> Hizi ndio zitajazwa tukitengeza hio ecosystem ya my app network ndio watu wasieze kuchange things. 
*Used to declare variables that can only be assigned a value once.*


<!-- continue: -->

Specifying types is handy when you initialize a list with contents of a subtype, 
but still want the list to be List<BaseType>:

final aListOfBaseType = <BaseType>[SubType(), SubType()];


<!-- Exercise -->
/ Assign this a list containing 'a', 'b', and 'c' in that order:
final aListOfStrings = ['a','b', 'c'];

// Assign this a set containing 3, 4, and 5:
final aSetOfInts = {3,4,5};

// Assign this a map of String to int so that aMapOfStringsToInts['myKey'] returns 12:
final aMapOfStringsToInts = {'myKey': 12};

// Assign this an empty List<double>:
final anEmptyListOfDouble = <double>[];

// Assign this an empty Set<String>:
final anEmptySetOfString = <String>{};

// Assign this an empty Map of double to int:
final anEmptyMapOfDoublesToInts = <double, int>{};



<!-- ARROW SYNTAX -->
This arrow syntax is a way to define a function that executes the expression to its right and returns its value.

bool hasEmpty = aListOfStrings.any((s) {
  return s.isEmpty;
});

Simpler version:
bool hasEmpty = aListOfStrings.any((s) => s.isEmpty);

we execute the .isEmpty method

<!-- Excercise: ilikua tricky(failure on try one) -->

class MyClass {
  int value1 = 2;
  int value2 = 3;
  int value3 = 5;

  // Returns the product of the above values:
  int get product => value1 * value2 * value3;

  // Adds 1 to value1:
  void incrementValue1() => value1 += 1;

  // Returns a string containing each item in the
  // list, separated by commas (e.g. 'a,b,c'):
  String joinWithCommas(List<String> strings) => strings.join(',');
}

# CASCADES #




<!-- EXERCISE -->

To perform a sequence of operations on the same object, use cascades (..). We've all seen an expression like this:

    myObject.someMethod()

It invokes someMethod() on myObject, and the result of the expression is the return value of someMethod().

Heres the same expression but with cascades:

myObject..someMethod()

// The return result is not the value of someMethod() but rather  a reference to myObject.

Using cascades, you can chain together operations that would otherwise require separate statements. For example, consider the following code, which uses the conditional member access operator (?.) to read properties of button if it isn't null:

        final button = web.document.querySelector('#confirm');
        button?.textContent = 'Confirm';
        button?.classList.add('important');
        button?.onClick.listen((e) => web.window.alert('Confirmed!'));
        button?.scrollIntoView();


To instead use cascades, you can start with the null-shorting cascade (?..), which guarantees that none of the cascade operations are attempted on a null object. Using cascades shortens the code and makes the button variable unnecessary:

    web.document.querySelector('#confirm')
        ?..textContent = 'Confirm'
        ..classList.add('important')
        ..onClick.listen((e) => web.window.alert('Confirmed!))
        ..scrollIntoView();


<!-- EXERCISE: (tuff) -->

        class BigObject {
        int anInt = 0;
        String aString = '';
        List<double> aList = [];
        bool _done = false;

        void allDone() {
            _done = true;
        }
        }

        BigObject fillBigObject(BigObject obj) {
        // Create a single statement that will update and return obj:
        return obj
            ..anInt = 1
            ..aString = 'String'
            ..aList.add(3.0)
            ..allDone();
        
        }

<!--
Use Case:? refactor
 -->


# GETTERS AND SETTERS #

You can define getters and setters whenever you need more control over a property than a simple field allows.


For example, you can make sure a property's value is valid:
*Validation*

        class MyClass {
        int _aProperty = 0;

        int get aProperty => _aProperty;

        set aProperty(int value) {
            if (value >= 0) {
            _aProperty = value;
            }
        }
        }

*Encapsulation*        
        <!-- QuickClass:     
        The _ represents private variable. Can also be assigned to a class. They are only accessible within the file they have been declared in. 
        -->

*Define a computed property*
You can also use a getter to define a computed property:

class MyClass {
  final List<int> _values = [];

  void addValue(int value) {
    _values.add(value);
  }

  // A computed property.
  int get count {
    return _values.length;
  }
}





<!-- EXERCISE -->
        class InvalidPriceException {}

        class ShoppingCart {
        List<double> _prices = [];

*this is the format for getting the sum of values in a list*
        // TODO: Add a "total" getter here:
        double get total => _prices.fold(0, (e, t) => e + t);
        
*adding prices to a list using a setter*
        // TODO: Add a "prices" setter here:
        set prices(List<double> value) {
            if (value.any((p) => p > 0)) {
            throw ();
            }
            _prices = value;
          }
        }


To calculate the total sum of prices from a list in Dart, you can use several methods. One common approach is to use the fold method to accumulate the sum. For a list of objects where each object has a price or amount field, you can use:

total=list.fold(0,(sum,item)⇒sum+item.price)



