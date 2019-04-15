Inheritance in most class-based object-oriented languages is a mechanism in which one object acquires all the properties and behaviors of another object. JavaScript is not a class-based language although class keyword is introduced in ES2015, it is just a syntactical layer. JavaScript still works on a prototype chain.

In this article, we will learn JavaScript Inheritance Using both prototype-based and ES2015 class keyword with examples.

# JavaScript Inheritance Using Prototype
```javascript
// super class
function Person(first, last, age, gender, interests) {
    this.name = {
        first,
        last
    };
    this.age = age;
    this.gender = gender;
    this.interests = interests;
};

// create a method on the constructor's prototype
Person.prototype.greeting = function() {
    console.log('Hi! I\'m ' + this.name.first + '.');
};

// create a method on the constructor's prototype
Person.prototype.farewell = function() {
    console.log(this.name.first + ' has left the building. Bye for now!');
}

// create a object of person class
var person1 = new Person('Tammi', 'Smith', 17, 'female', ['music', 'skiing', 'kickboxing']);

// create a subclass
function Teacher(first, last, age, gender, interests, subject) {

    // call to super class constructor
    Person.call(this, first, last, age, gender, interests);
    this.subject = subject;
}

// subclass extends super class
Teacher.prototype = Object.create(Person.prototype);
Teacher.prototype.constructor = Teacher;

// define a new greeting() function on the Teacher() constructor. 
Teacher.prototype.greeting = function() {
    var prefix;
    if (this.gender === 'male' || this.gender === 'Male' || this.gender === 'm' || this.gender === 'M') {
        prefix = 'Mr.';
    } else if (this.gender === 'female' || this.gender === 'Female' || this.gender === 'f' || this.gender === 'F') {
        prefix = 'Mrs.';
    } else {
        prefix = 'Mx.';
    }
    console.log('Hello. My name is ' + prefix + ' ' + this.name.last + ', and I teach ' + this.subject + '.');
};

// create subclass object
var teacher1 = new Teacher('Dave', 'Griffiths', 31, 'male', ['football', 'cookery'], 'mathematics');

console.log(teacher1.farewell()); // calling super class method using subclass object
console.log(teacher1.greeting());
console.log(teacher1.subject);

// Student class!
function Student(first, last, age, gender, interests) {
    Person.call(this, first, last, age, gender, interests);
}

// subclass extends super class
Student.prototype = Object.create(Person.prototype);
Student.prototype.constructor = Student;


Student.prototype.greeting = function() {
    console.log('Yo! I\'m ' + this.name.first + '.');
};

var student1 = new Student('Liz', 'Sheppard', 17, 'female', ['ninjitsu', 'air cadets']);
console.log(student1.farewell()); // calling super class method using subclass object
console.log(student1.greeting());
```
# Javascript Inheritance using ECMAScript 2015 Classes
ECMAScript 2015 introduces class syntax to JavaScript as a way to write reusable classes using easier, cleaner syntax, which is more similar to classes in C++ or Java. In this section we'll convert the Person and Teacher examples from prototypal inheritance to classes, to show you how it's done.

```javascript
class Person {
    constructor(first, last, age, gender, interests) {
        this.name = {
            first,
            last
        };
        this.age = age;
        this.gender = gender;
        this.interests = interests;
    }

    greeting() {
        console.log(`Hi! I'm ${this.name.first}`);
    };

    farewell() {
        console.log(`${this.name.first} has left the building. Bye for now!`);
    };
}

class Teacher extends Person {
    constructor(first, last, age, gender, interests, subject, grade) {
        super(first, last, age, gender, interests);

        // subject and grade are specific to Teacher
        this.subject = subject;
        this.grade = grade;
    }
}


let snape = new Teacher('Severus', 'Snape', 58, 'male', ['Potions'], 'Dark arts', 5);
snape.greeting(); // Hi! I'm Severus.
snape.farewell(); // Severus has left the building. Bye for now.
snape.age // 58
snape.subject; // Dark arts
```

# References
https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Inheritance