1. [Header]()
2. [Indentation and Spacing]()
3. [Methods]()
4. [Attributes/Variables]()
5. [Line Length]()
6. [Comments]()
    * [6.1. Method Comments]()
    * [6.2. Single Line/Multiple Lines Comments]()
    * [6.3. Statement Comments]()
    * [6.4. File Initial Comment]()
7. [Keys & Indent]()
    * [7.1. General Rules]()
    * [7.2. Blank Lines]()
    * [7.3. Blank Spaces]()
    * [7.4. Line Breakers]()
    * [7.5. Annotations]()
8. [Test]()
9. [Exceptions]()
10. [Asserts]()
11. [A Very Brief Example]()

# **1. Header**
The header must content the class name, file name and description of the class. The lines of # contains 70 #.

```
######################################################################
# File name: comments_controller.rb
# Class name: CommentsController
# Description: Controller used to communicate with the view highways/show
######################################################################
```

# **2. Indentation and Spacing**
The indentation levels are defined with two spaces instead of a TAB, and a single blank line must be used to separate methods from a class, or logical blocks within methods.

* There are only one statement per line.
```
# wrong
puts 'testcase'; # superfluous semicolon

puts 'test'; puts 'case' # two expressions on the same line

#right
puts 'testcase'

puts 'test'
puts 'case'
```
* Classes with no body definitions are not defined in a single-line format.
```
#wrong
PaymentClass = Class.new(Payment)

#right
class Payment < ActiveRecord::Base
    #content starts here
end
```
* Methods also must not be defined in a single-line format.
```
#wrong
def refresh!; something; something_else; end

#right
def refresh!
    s = SanctionType.find_by_description(self.description)
end
```

* Spaces are used after:
     * commas
     * colons
     * operators
     * semicolons
     * around {, [, ( and before }, ] and )
     * Spaces are also used before operators.
     * The exception regarding operators is the exponent operator.
     * No spaces are used after !.
```#wrong
array = [element1,element2,element3]

puts "(I'm a string)"
puts "[I'm a string]"
puts "{I'm a string}"

range1 = ( 1 .. 10 )

exponent_variable = 2 ** 5

false_boolean = ! true

#right
array = [ element1, element2, element3 ]

puts "( I'm a word )"
puts "[ I'm a string ]"
puts "{ I'm a string }"

range1 = (1..10)

exponent_variable = 2**5

false_boolean = !true
```
* No spaces are used inside range operators.
* The when statement is indented one level deeper than case statement.
```
#wrong
case
when variable.action == ''
  puts 'Case 1'
when variable.action == 'variable_action'
  puts 'Case 2'
when variable.action == 'wrong_variable_action'
  puts 'Case 3'
else
  variable.action
end

#right
case
when variable.action == ''
        puts 'Case 1'
    when variable.action == 'variable_action'
        puts 'Case 2'
    when variable.action == 'wrong_variable.action'
        puts 'Case 3'
    else
        variable.action
end
```

# **5. Line length**
 Each line must contain a maximum of 80 characters, 

# **6. Comments**


### **6.2 Single Line/Multiple Lines Comments**



### **6.3 Statement Comments**


### **6.4 File Initial Comment**


# **7. Keys & Indent:**

### **7.1 General Rules**


### **7.2 Blank Lines**


### **7.3 Blank Spaces**



### **7.4 Line Breakers**



### **7.5 Annotations**



# **8. Test**


# **9. Exceptions**


# **10. Asserts**



# **11. A Very Brief Example**
