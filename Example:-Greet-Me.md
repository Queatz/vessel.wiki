A simple web form that allows the user to input their name and click a button to be greeted with an alert.

**index.html.v**
```javascript
Html [
    Head [
        title: 'Vessel Example'
        stylesheets: [:styles.css]
    ]

    Body [
        Form [
            Input [
                placeholder: 'Enter your name'
                click: :app.js.greet
            ]

            Button [
                type: 'submit'
                value: 'Greet me!'
            ]
        ]
    ]
]
```

**styles.css.v**
```javascript
Body: [
    background: '#f0f0f0'
    color: '#101010'
]
```

**app.js.v**
```javascript
:w3.org.web.alert

greet String {
    alert ('Hi {name}!' format [name: ..])
}
```