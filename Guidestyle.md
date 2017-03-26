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

* Every variable must be initialized.

```
#wrong
user_name
user_age

#right
user_name = ""
user_age = 0
:: is used only for constants and constructors. Not for regular method invocation.
```
```
#wrong
PaymentClass::payment_class_method

#right
PaymentClass.payment_class_method
EnterpriseModule::EnterpriseSomeClass::SOME_CONST
```

* Optional parameters are defined at the end of the parameters list. Each must be used instead of for, unless it is unavoidable.

```
#wrong
def last_sanction
  sanctions = [ "section1","section2","section3" ]

  for sanction in sanctions
    puts sanction
  end
end

#right
def last_sanction
  sanctions = [ "section1","section2","section3" ]

  sanctions.each do |sanction|
    puts sanction
  end
end
```

* Use if/else statement to express conditions. The condition of a if/else statement is written on the same line and between parenthesis, and the body of an if/else statement is closed by {}. Opening braces are written on the same line.

```
#wrong
if 5 > 4
  puts "It's true"
end

#right
if ( 5 > 4 )
  puts "It's true"
end
```

* Every if statement must have an additional else statement.

```
#wrong
user_name = "Bob"

if(user_name != nil){
  puts user_name
  }
end

#right
if( user_name != nil ){
  puts user_name
  }
else{
  #nothing to do!
  }
end
```

* Only one expression per line is used in the body of a constructor, like if/else. comment: # (* The nested form if x;... must not be used.)
* Ternary Operator ?: must not be used. if/then/else/end must be used instead.
* The operator ! must be used instead of not.
* The operators && and || must not be used. Instead, are used the keywords and and or.

```
#wrong
if ( 5 > 4 && 6 > 5 ){
  puts "It's true"
  }
end

if ( 5 > 4 || 6 > 5 ){
  puts "It's true"
  }
end

#right

if ( 5 > 4 and 6 > 5 ){
  puts "It's true"
  }
end

if ( 5 > 4 or 6 > 5 ){
  puts "It's true"
  }
end
```

`unless` must not be used with `else`. `if` must be used instead.

* Parenthesis around parameters of methods that are part of an internal DSL, such as Rake, Rails or RSpec, methods that have a keyword status in Ruby, like attr_reader or puts, and attribute access methods, must be omitted. In any other methods, parenthesis must be used around parameters.

```
#wrong
class Payment
  attr_reader( :name, :date )
  # content starts here
end

#right
class Payment
  attr_reader :value, :date
  # content starts here
end
```

# **4. Naming**

* Class names are `CamelCase`.

* Methods and variables are `snake_case`.

* Names are defined in english.
  * snake_case is used for:
  * symbols
  * methods
  * variables
  * naming files
  * naming directories
```
#wrong
def LastPayment
  puts paymentVariable
end

#right
def last_payment
  puts payment_variable
end
```
```
#wrong
sanctioType.rb
#right
sanction_type.rb
```
```
#wrong
App/allModels/sanction_type.rb

#right
app/all_models/sanction_type.rb
```
```
#wrong
class User_controller < ActiveRecord::Base
  #class content
end

#right
class UserController < ActiveRecord::Base
  #class content
end
```

* ```SCREAMING_SNAKE_CASE``` is used for constants and global variables.
```
#wrong
constant_sanction = "I'm a constant"

#right
CONSTANT_SANCTION = "I'm a constant"
```

# ** 5. Comments**

* Use block comments instead of single line comments.

```
#wrong
=begin
comment line
another comment line
=end

#right
# good
# Comment line.
# Another comment line.
```

* Comments are written in english.
* Comments longer than one word are Capitalized, and end with a period. A space is used after a period.

```
#wrong

# i'm a long comment, you should've notice that my lenght is being
# greater quickly

#right

# I'm a long comment, you should've notice that my lenght is being
# Greater quickly.
```

* Comments of each method must have description,parameters and its return.

```
# Description: Searchs for a enterprise according the params sent by user,
# once did it, return a set of enterprises with pagination.
# Parameters: none.
# Return: @enterprises.
```