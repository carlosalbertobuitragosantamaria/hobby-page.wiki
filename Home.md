# Hobby Page

I will be explaining this projects in the following sections:
* Header
* Main Content
* Footer

## Header

The header contains a title `Give Life Back to Hobbies` which is a take on the Daft Punk's song `Give life Back to Music`.

As a request by the course organisers it also includes the current date, which I chose to display as `day of the week - month - day of the month - year`.

The title of the page uses `<h1>` header. 
* `<h1>` tags are important for user experience and SEO. 
* Every page should have at least one `<h1>`.

The date is wrapped in a `<span>` tag. 
* `<span>` is a generic container that doesn't inherently represent anything.
* It can be useful for styling content.
* It is similar to a `<div>` although `<div>` is a block element whereas `<span>` is an inline element.

### new Date()

When `new Date()` is called is returns an object:

`Sun Mar 26 2023 12:34:09 GMT+0100 (British Summer Time)`

But that's too long. I only want the section that says `Sun Mar 26 2023`

Well that's easy. All I need to do is transform the object into a string:

```javascript
const date = new Date().toString();
```

And then take the characters I need using the `substring()` method:

```javascript
const date = new Date().toString().substring(0, 15);
```

`substring(0, 15)` returns indexes 0 to 15 and removes the rest. But I didn't think of that when I made the page did I? :dizzy_face:

Besides the code might not work if say, it's `Mar 1` (less characters) or if we get to year 10,000 (more characters!) :zzz:

Anyhow, that not how I did it then. 

### getDay() getMonth() getDate() getFullYear()

having our date object stored in a constant `date` then the process is quite simple, right?

* `const dayOfWeek = date.getDay();`
* `const month = date.getMonth();`
* `const dayOfMonth = date.getDate();`
* `const year = date.getFullYear();`

Note that you shouldn't use the method `getYear`. for 2023 `getYear` returns `123` and I haven't got time for that right now. Just know that it's deprecated, which is a fancy word for 'don't use it'.

That's it right? Not quite. The above methods return numbers. But I want the days of the week in words not numbers.

Also, `getDay()` for Sunday returns `0` and the getDate() for the first day of the months also returns `0`.

### Switch Statement

So to magically transformed our numbers into a proper date we use `switch` which is a bit like an `if` statement but more efficient for this case.

```javascript
let dayOfWeek;
	switch (date.getDay()) {
		case 0:
			dayOfWeek = 'Sunday';
			break;
		case 1:
			dayOfWeek = 'Monday';
			break;
		case 2:
			dayOfWeek = 'Tuesday';
			break;
		case 3:
			dayOfWeek = 'Wednesday';
			break;
		case 4:
			dayOfWeek = 'Thursday';
			break;
		case 5:
			dayOfWeek = 'Friday';
			break;
		case 6:
			dayOfWeek = 'Saturday';
	}
```

The code above says: if `0` give me `Sunday`, if `1` give me `Monday` and so on.

And for the month:

```javascript
let month;
	switch(date.getMonth()) {
	case 0:
		month = 'January';
		break;
	case 1:
		month = 'February';
		break;
	case 2:
		month = 'March';
		break;
	case 3:
		month = 'April';
		break;
        ...
	}
```

All we need to do after is create a function that can be called when we need to:

```javascript
const formattedDate = () => {
	const date = new Date();

	let dayOfWeek;
	switch (date.getDay()) {
		case 0:
			dayOfWeek = 'Sunday';
			break;
		case 1:
			dayOfWeek = 'Monday';
			break;
		...
	}

	let month;
	switch(date.getMonth()) {
	case 0:
		month = 'January';
		break;
	case 1:
		month = 'February';
		break;
	...
	}

	const dayOfMonth = date.getDate();
	const year = date.getFullYear();

	return `${dayOfWeek} ${month} ${dayOfMonth} ${year}`;
}
```

To end, we just need to grab an element from our HTML and call our function there:

```javascript
document.querySelector('.classNameHere').innerHTML = formattedDate();
```
