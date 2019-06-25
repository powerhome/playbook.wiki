In playbook, there is a kit generator.

## Usage
```bash
rails generate kit "Button"
```

##### Options
```bash
# Defining props
rails generate kit "Button" --props text variant disabled

# Defining props with type
rails generate kit "Button" --props text:string variant:array disabled:boolean
```

### Rails Kit
```bash
Create RAILS kit? (y/N)
# If your kit will need a rails version, type `y` and hit enter
```

### React Kit
```bash
Create REACT kit? (y/N)
# If your kit will need a react version, type `y` and hit enter
```