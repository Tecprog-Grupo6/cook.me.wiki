1. [Header](https://github.com/Tecprog-Grupo6/cook.me/wiki/Guidestyle#1-header)
2. [Indentation and Spacing](https://github.com/Tecprog-Grupo6/cook.me/wiki/Guidestyle#2-indentation-and-spacing)
3. [Syntax]()
4. [Naming]()
5. [Comments]()
6. [Classes and modules]()
7. [Exceptions]()
8. [Collections]()
9. [References]()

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
The indentation levels are defined with two spaces instead of a TAB.  Each line must contain a maximum of 80 characters, and a single blank line must be used to separate methods from a class, or logical blocks within methods.

```
#wrong
def enterprise_group_ranking

  @quantity = params[:sanctions_count]
  @enterprises = Enterprise.where(sanctions_count: @quantity).paginate(:page => params[:page], :per_page => 10)

end
def payment_group_ranking

  @quantity = params[:payments_count]
  @enterprises = Enterprise.where(payments_count: @quantity).paginate(:page => params[:page], :per_page => 10)

end

#right
def enterprise_group_ranking
  @quantity = params[:sanctions_count]
  @enterprises = Enterprise.where(sanctions_count: @quantity).paginate(:page => params[:page], :per_page => 10)
end

def payment_group_ranking
  @quantity = params[:payments_count]
  @enterprises = Enterprise.where(payments_count: @quantity).paginate(:page => params[:page], :per_page => 10)
end
```

* There are only one statement per line.
```
#wrong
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
* The **when** statement is indented one level deeper than **case** statement.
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
* Parameters of method calls, when spamming more than one line, are indented.

```
#wrong
def a_simple_method ( argument_one, argument_two, argument_three, argument_four,argument_five, argument_six, argument_seven)
    #content starts here
end

#right
def a_simple_method ( argument_one,
                      argument_two,
                      argument_three,
                      argument_four,
                      argument_five,
                      argument_six,
                      argument_seven )
    #content starts here
end
```
# **3. Syntax**

# **4. Naming**

Class names are `CamelCase`.

Methods and variables are `snake_case`.
