# Supported Config Options

## Table of Contents
1. [example config](#example-config)
2. [General](#general) (Required)
3. [Tray](#tray) (Optional)
4. [Volume](#volume) (Optional)
5. [Workspaces](#workspaces) (Optional)
6. [Time](#time) (Optional)
7. [Launcher](#launcher) (Optional)
8. [Deprecated / Being deprecated](#deprecated-/-being-deprecated)


## example config
```json
{
    "general": {
        "height": 33,
        "opacity": 40,
        "font-size": 16
    },
    "power": {
        "icon": ""
    },
    "tray": {
        "padding": 5
    },
    "volume": {
        "icon": "🔊",
        "scroll": true
    },
    "workspaces": {
        "current-color": "#0053a0",
        "click": true
    },
    "time": {
        "click": true
    },
    "launcher": {
        
        "click": true,
        "color": "hotpink"
    }
}

```

## General
`Required`
### Example
```json
{
    "general": {
        "height": 1
    }
}
```

### Fields
- height
    - `int`
    - optional
- width
    - `int`
    - optional
- margin-top
    - `int`
    - optional
- margin-right
    - `int`
    - optional
- margin-left
    - `int`
    - optional
- font-size
    - `int`
    - optional
- opacity
    - `float64`
    - optional


## Tray
`Optional`

### Example
```json
{
    "tray": {
        "padding": 20
    }
}
```

### Fields

- padding
    - `int`
    - optional

## Volume
`Optional`

### Example
```json
{
    "volume": {
        "scroll": false,
        "icon": "🔊"
    }
}
```

### Fields

- scroll
    - `boolean`
    - optional
- icon
    - string (Literal string will be rendered so emoji etc are 👌)
    - optional

## Workspaces
`Optional`

### Example
```json
{
    "workspaces": {
        "current-color": "#0053a0",
        "click": true
    },
}
```

### Fields

- current-color
    - `string`
    - optional
- click
    - `boolean`
    - optional

## Time
`Optional`

### Example
```json
{
    "time": {
        "click": true
    },
}
```

### Fields

- click
    - `boolean`
    - optional

## Launcher
`Optional`

### Example
```json
{
    "launcher": {
        "click": true
    },
}
```

### Fields

- click
    - `boolean`
    - optional


# Deprecated / Being deprecated


## Olkb
`Optional`

### Example
```json
{
    "olkb": {
        "enable": true,
        "order": ""
    },
}
```

### Fields

- enable
    - `boolean`
    - optional
- order
    - `string`
    - optional
