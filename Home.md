# List - a mutable type

Let's try to modify the list that was passed to a method:

    def try_to_change_list_contents(the_list):
        print 'got', the_list
        the_list.append('four')
        print 'changed to', the_list

    outer_list = ['one', 'two', 'three']

    print 'before, outer_list =', outer_list
    try_to_change_list_contents(outer_list)
    print 'after, outer_list =', outer_list

Output:

    before, outer_list = ['one', 'two', 'three']
    got ['one', 'two', 'three']
    changed to ['one', 'two', 'three', 'four']
    after, outer_list = ['one', 'two', 'three', 'four']

Since the parameter passed in is a reference to outer_list, not a copy of it, we can use the mutating list methods to change it and have the changes reflected in the outer scope.

Now let's see what happens when we try to change the reference that was passed in as a parameter:

    def try_to_change_list_reference(the_list):
        print 'got', the_list
        the_list = ['and', 'we', 'can', 'not', 'lie']
        print 'set to', the_list

    outer_list = ['we', 'like', 'proper', 'English']

    print 'before, outer_list =', outer_list
    try_to_change_list_reference(outer_list)
    print 'after, outer_list =', outer_list

Output:

    before, outer_list = ['we', 'like', 'proper', 'English']
    got ['we', 'like', 'proper', 'English']
    set to ['and', 'we', 'can', 'not', 'lie']
    after, outer_list = ['we', 'like', 'proper', 'English']

Since the the_list parameter was passed by value, assigning a new list to it had no effect that the code outside the method could see. The the_list was a copy of the outer_list reference, and we had the_list point to a new list, but there was no way to change where outer_list pointed.

# String - an immutable type

It's immutable, so there's nothing we can do to change the contents of the string

Now, let's try to change the reference

    def try_to_change_string_reference(the_string):
        print 'got', the_string
        the_string = 'In a kingdom by the sea'
        print 'set to', the_string

    outer_string = 'It was many and many a year ago'

    print 'before, outer_string =', outer_string
    try_to_change_string_reference(outer_string)
    print 'after, outer_string =', outer_string

Output:

    before, outer_string = It was many and many a year ago
    got It was many and many a year ago
    set to In a kingdom by the sea
    after, outer_string = It was many and many a year ago

![](http://i.stack.imgur.com/FdaCu.png)