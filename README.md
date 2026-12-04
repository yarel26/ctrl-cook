import tkinter as tk
from tkinter import ttk, messagebox, simpledialog
import calendar
import os
import math


from nutrition_logic import (FIELDS, LABELS, UNITS, MEALS, FOLDER,
                             load_data, save_data, load_recipes, load_plans,
                             valid_number, get_grams, ingredient_key,
                             calculate_recipe, filter_plans, calculate_summary,
                             update_plans, display_date, storage_date, month_meals)


try:
    from PIL import Image, ImageTk
except ImportError:
    Image = None


BG = '#FFF8F0'
CARD = '#F5E6D3'
FG = '#70452A'
ACCENT = '#D9A77B'
DARK = '#8B5E3C'
WHITE = '#FFFFFF'
MUTED = '#8B5E3C'
BORDER = '#DFC4AA'
FIELD = '#FFF3E5'

def clear_page():
    for widget in body.winfo_children():
        widget.destroy()


def label(parent, text, small=False):
    size = 9 if small else 12
    colour = MUTED if small else FG
    widget = tk.Label(parent, text=text, bg=BG, fg=colour, font=('Arial', size),
                      wraplength=440, justify='left')
    widget.pack(anchor='w', padx=12, pady=3)
    return widget


def load_icon(name, variant='active'):

    filename = name.lower() + '_' + variant + '.png'
    return tk.PhotoImage(file=os.path.join(FOLDER, 'icons', filename))


def add_icon(widget, name, variant='active', compound='left'):
    photo = load_icon(name, variant)
    widget.config(image=photo, compound=compound)
    widget.icon_photo = photo
    return widget


def button(parent, text, command):
    widget = tk.Button(parent, text=text, command=command, bg=ACCENT, fg=FG,
                       relief='flat', font=('Arial', 10), pady=3)
    icons = {'Apply Filter': 'Filter', 'Search / Show All': 'Search',
             'Find Recipes': 'Search', 'Save Ingredient': 'Save',
             'Save Meal Plan': 'Save', 'Remove Meals for Selected Date': 'Delete',
             'Confirm': 'Save'}
    if text in icons:
        variant = 'white' if text in ['Apply Filter', 'Find Recipes', 'Save Meal Plan'] else 'active'
        add_icon(widget, icons[text], variant)
    widget.pack(fill='x', padx=12, pady=3)
    return widget


def heading(text, instruction, settings=False):
    header = tk.Frame(body, bg=BG)
    header.pack(fill='x', padx=16, pady=(14, 1))
    tk.Label(header, text=text, bg=BG, fg=FG,
             font=('Arial', 20, 'bold')).pack(side='left')
    if settings:
        settings_button = tk.Button(header, command=show_ingredients, bg=CARD,
                                    fg=FG, relief='flat', padx=8, pady=6)
        add_icon(settings_button, 'Settings').pack(side='right')
    label(body, instruction, True)


def form_row(parent, row, text):

    tk.Label(parent, text=text, bg=BG, fg=FG, anchor='w',
             font=('Arial', 10)).grid(row=row, column=0, sticky='w', pady=5)
    tk.Label(parent, text=':', bg=BG, fg=FG).grid(row=row, column=1, padx=(6, 10))
    parent.columnconfigure(2, weight=1)


def recipe_photo(widget, recipe, width=100, height=70):

    widget.config(image='', text='No photo', bg=CARD, fg=MUTED)
    widget.image = None
    path = recipe.get('dish_image', '')
    if not isinstance(path, str) or not path:
        return
    path = os.path.join(FOLDER, path)
    try:
        if Image is not None:
            with Image.open(path) as picture:
                picture.thumbnail((width, height))
                photo = ImageTk.PhotoImage(picture.copy())
        else:
            photo = tk.PhotoImage(file=path)
            scale = max(1, math.ceil(photo.width()/width), math.ceil(photo.height()/height))
            photo = photo.subsample(scale)
        widget.config(image=photo, text='')
        widget.image = photo
    except (OSError, tk.TclError, ValueError):
        widget.config(text='Photo unavailable')


def dropdown(parent, variable, values):
    widget = ttk.Combobox(parent, textvariable=variable, values=values, state='readonly')
    widget.pack(fill='x', padx=12, pady=3)
    return widget


def show_output(widget, text):
    widget.config(state='normal')
    widget.delete('1.0', 'end')
    widget.insert('end', text)
    widget.config(state='disabled')


def output_box(parent, height):
    widget = tk.Text(parent, height=height, bg=FIELD, fg=FG, wrap='word', font=('Consolas', 10), relief='flat', padx=9, pady=6)
    widget.pack(fill='both', expand=True, padx=12, pady=5)
    widget.config(state='disabled')
    return widget


def format_total(total, missing):
    text = ''
    if missing:
        text = 'Partial result - missing data; totals are incomplete.\n'
    for index in range(len(FIELDS)):
        text += LABELS[index].ljust(15) + ': ' + format(total[FIELDS[index]], '.1f') + ' ' + UNITS[index] + '\n'
    if missing:
        text += '\nMissing information:\n' + '\n'.join(missing)
    return text



def choose_date(target, month_only=False, on_select=None):
    window = tk.Toplevel(root)
    window.title('Choose month' if month_only else 'Choose date')
    window.configure(bg=BG)
    window.transient(root)
    year = tk.StringVar(window, value=storage_date(target.get())[:4])
    month = tk.StringVar(window, value=storage_date(target.get())[5:7])
    selected_day = tk.IntVar(window, value=0)
    years = []
    for value in range(2020, 2041):
        years.append(str(value))
    months = []
    for value in range(1, 13):
        months.append(format(value, '02d'))
    dropdown(window, year, years)
    dropdown(window, month, months)
    days = tk.Frame(window, bg=BG)
    days.pack(padx=10, pady=5)

    def draw_days(event=None):
        for widget in days.winfo_children():
            widget.destroy()
        selected_day.set(0)
        if month_only:
            return
        headings = ['Mo', 'Tu', 'We', 'Th', 'Fr', 'Sa', 'Su']
        for column in range(7):
            tk.Label(days, text=headings[column], bg=BG, fg=FG).grid(row=0, column=column)
        weeks = calendar.monthcalendar(int(year.get()), int(month.get()))
        for row in range(len(weeks)):
            for column in range(7):
                day = weeks[row][column]
                if day != 0:
                    tk.Radiobutton(days, text=str(day), value=day, variable=selected_day,
                                   indicatoron=False, width=3, bg=CARD, fg=FG, activebackground=ACCENT, selectcolor=ACCENT).grid(row=row+1, column=column)

    def confirm():
        period = year.get() + '-' + month.get()
        if not month_only:
            if selected_day.get() == 0:
                messagebox.showinfo('Calendar', 'Please select a day.', parent=window)
                return
            period += '-' + format(selected_day.get(), '02d')
        target.set(display_date(period))
        window.destroy()
        if on_select is not None:
            on_select()

    for widget in window.winfo_children():
        if isinstance(widget, ttk.Combobox):
            widget.bind('<<ComboboxSelected>>', draw_days)
    draw_days()
    button(window, 'Confirm', confirm)



def show_nutrition():
    clear_page()
    heading('Nutrition Tracking', 'View nutrient totals for scheduled recipes. Demo data only.', True)
    form = tk.Frame(body, bg=BG)
    form.pack(fill='x', padx=16, pady=(4, 0))
    form_row(form, 0, 'Tracking Type')
    choice = ttk.Combobox(form, textvariable=filter_mode,
                          values=['Daily', 'Monthly', 'Meal Time'], state='readonly')
    choice.grid(row=0, column=2, sticky='ew')
    choice.bind('<<ComboboxSelected>>', change_mode)
    form_row(form, 1, 'Date / Month')
    date_button = tk.Button(form, textvariable=filter_period, bg=CARD, fg=FG, relief='flat',
                            command=open_filter_calendar)
    add_icon(date_button, 'Planner', compound='right').grid(row=1, column=2, sticky='ew')
    form_row(form, 2, 'Meal Type')
    ttk.Combobox(form, textvariable=filter_meal, values=['All Meals'] + MEALS,
                 state='readonly').grid(row=2, column=2, sticky='ew')
    label(body, 'Choose a date or month, then select a meal type.', True)
    button(body, 'Apply Filter', apply_filter).config(bg=DARK, fg=WHITE)
    label(body, 'Nutrient Summary')
    cards = tk.Frame(body, bg=BG)
    cards.pack(fill='x', padx=12)
    global card_values, summary_box
    card_values = {}
    for index in range(4):
        card = tk.Frame(cards, bg=CARD, padx=10, pady=6)
        card.grid(row=index//2, column=index%2, sticky='nsew', padx=4, pady=3)
        cards.columnconfigure(index%2, weight=1, uniform='cards')
        tk.Label(card, text=LABELS[index], bg=CARD, fg=MUTED, anchor='w',
                 font=('Arial', 10)).pack(fill='x')
        value = tk.Label(card, text='— ' + UNITS[index], bg=CARD, fg=FG,
                         font=('Arial', 17, 'bold'), anchor='w')
        value.pack(fill='x')
        card_values[FIELDS[index]] = value
    summary_box = output_box(body, 8)
    show_output(summary_box, 'Apply filters to view micronutrients and matching recipes.')
    row = tk.Frame(body, bg=BG)
    row.pack(fill='x', padx=12, pady=4)
    tk.Button(row, text='Recipe Details', command=show_recipes, bg=CARD, fg=FG,
              relief='flat', pady=5).pack(side='left', fill='x', expand=True, padx=(0, 3))
    tk.Button(row, text='Explore Recipes', command=show_recommendations, bg=CARD, fg=FG,
              relief='flat', pady=5).pack(side='left', fill='x', expand=True, padx=(3, 0))
    highlight_nav('Nutrition')


def change_mode(event=None):
    period = storage_date(filter_period.get())[:7]
    if filter_mode.get() == 'Daily':
        filter_period.set(display_date(period + '-01'))
    else:
        filter_period.set(display_date(period))
    for index in range(4):
        card_values[FIELDS[index]].config(text='— ' + UNITS[index])
    show_output(summary_box, 'Select filters and click Apply Filter.')


def open_filter_calendar():
    choose_date(filter_period, filter_mode.get() != 'Daily')


def apply_filter():
    plans = load_plans()
    mode = filter_mode.get()
    period = storage_date(filter_period.get())
    meal = filter_meal.get()
    matches = filter_plans(plans, mode, period, meal)
    for index in range(4):
        card_values[FIELDS[index]].config(text='— ' + UNITS[index])
    if len(matches) == 0:
        show_output(summary_box, 'No scheduled meals found. Try another date or filter.')
        return
    recipes = load_recipes()
    database = load_data('nutrition_data.json', {})
    weights = load_data('nutrition_weights.json', {})
    total, missing = calculate_summary(matches, recipes, database, weights)
    for index in range(4):
        field = FIELDS[index]
        prefix = '≈ ' if missing else ''
        card_values[field].config(text=prefix + format(total[field], ',.1f') + ' ' + UNITS[index])
    text = filter_period.get() + ' | ' + filter_meal.get() + '\n'
    text += str(len(matches)) + ' scheduled recipe record(s)\n'
    if missing:
        text += 'Partial totals: missing data.\n'
    text += '\nMicronutrients\n'
    for index in range(4, len(FIELDS)):
        text += LABELS[index].ljust(15) + ': ' + format(total[FIELDS[index]], '.1f') + ' ' + UNITS[index] + '\n'
    text += '\nMatching recipes:\n'
    for plan in matches:
        text += display_date(plan['date']) + ' | ' + plan['meal_type'] + ' | ' + plan['recipe'] + '\n'
    if missing:
        text += '\nMissing information:\n' + '\n'.join(missing)
    show_output(summary_box, text)



def show_recipes():
    clear_page()
    heading('Recipe Nutrition', 'Select a recipe. New records in recipes.json are loaded automatically.')
    recipes = load_recipes()
    names = sorted(recipes.keys())
    selected = tk.StringVar(value=names[0] if names else '')
    selector = dropdown(body, selected, names)
    photo = tk.Label(body, bg=CARD, fg=MUTED, text='No photo', pady=8)
    photo.pack(fill='x', padx=12, pady=4)
    details = output_box(body, 12)

    def view_recipe(event=None):
        if selected.get() not in recipes:
            return
        recipe = recipes[selected.get()]
        recipe_photo(photo, recipe, 300, 130)
        weights = load_data('nutrition_weights.json', {})
        total, missing = calculate_recipe(recipe, load_data('nutrition_data.json', {}), weights)
        text = recipe['name'] + '\n\nIngredients:\n'
        items = recipe.get('dry', []) + recipe.get('liquid', [])
        for index in range(len(items)):
            grams = get_grams(recipe, items[index], index, weights)
            text += items[index]['name'].ljust(20) + ': ' + (str(grams) + ' g' if grams is not None else 'weight missing') + '\n'
        text += '\n' + format_total(total, missing)
        show_output(details, text)

    def set_quantities():
        if selected.get() not in recipes:
            return
        recipe = recipes[selected.get()]
        weights = load_data('nutrition_weights.json', {})
        saved = weights.get(recipe['name'], {})
        items = recipe.get('dry', []) + recipe.get('liquid', [])
        for index in range(len(items)):
            item = items[index]
            if valid_number(item.get('grams', item.get('gram')), True):
                continue
            old = get_grams(recipe, item, index, weights)
            grams = simpledialog.askfloat('Ingredient Weight', item['name'] + ' (grams)',
                                          initialvalue=old if valid_number(old, True) else None,
                                          minvalue=0.001, parent=root)
            if grams is not None and valid_number(grams, True):
                saved[ingredient_key(item, index)] = grams
        weights[recipe['name']] = saved
        save_data('nutrition_weights.json', weights)
        view_recipe()

    selector.bind('<<ComboboxSelected>>', view_recipe)
    button(body, 'View Recipe Nutrition', view_recipe)
    button(body, 'Set Missing Ingredient Quantities', set_quantities)
    button(body, 'Back to Nutrition', show_nutrition)
    view_recipe()



def show_ingredients():
    clear_page()
    heading('Ingredient Settings', 'Manage reference nutrient values per 100 g. Demo values are not verified.')
    database = load_data('nutrition_data.json', {})
    search = tk.StringVar()
    tk.Entry(body, textvariable=search).pack(fill='x', padx=12)
    items = tk.Listbox(body, height=8, exportselection=False)
    items.pack(fill='both', expand=True, padx=12, pady=4)
    details = output_box(body, 8)

    def refresh():
        items.delete(0, 'end')
        for name in sorted(database.keys()):
            if search.get().strip().lower() in name:
                items.insert('end', name)
        show_output(details, 'Select an ingredient to view, update or remove.')

    def selected_name():
        selection = items.curselection()
        if not selection:
            messagebox.showinfo('Ingredient', 'Select an ingredient first.')
            return None
        return items.get(selection[0])

    def view(event=None):
        if not items.curselection():
            return
        name = items.get(items.curselection()[0])
        text = name + ' | per 100 g\n'
        for index in range(len(FIELDS)):
            value = database[name].get(FIELDS[index], 'Unknown')
            text += LABELS[index].ljust(15) + ': ' + str(value) + ' ' + UNITS[index] + '\n'
        show_output(details, text)

    def edit_values(name, old):
        window = tk.Toplevel(root)
        window.title('Ingredient reference values')
        window.configure(bg=BG)
        entries = {}
        label(window, name + ' - values per 100 g')
        label(window, 'Use the food label or reference data; leave unknown values blank.', True)
        form = tk.Frame(window, bg=BG)
        form.pack(fill='x', padx=12)
        for index in range(len(FIELDS)):
            field = FIELDS[index]
            form_row(form, index, LABELS[index] + ' (' + UNITS[index] + ')')
            entry = tk.Entry(form)
            if old.get(field) is not None:
                entry.insert(0, str(old[field]))
            entry.grid(row=index, column=2, sticky='ew')
            entries[field] = entry

        def save_ingredient():
            record = {}
            for field in FIELDS:
                value = entries[field].get().strip()
                if value == '':
                    record[field] = None
                elif valid_number(value):
                    record[field] = float(value)
                else:
                    messagebox.showerror('Invalid value', 'Enter a non-negative number or leave blank.', parent=window)
                    return
            database[name] = record
            save_data('nutrition_data.json', database)
            window.destroy()
            refresh()

        button(window, 'Save Ingredient', save_ingredient)

    def add():
        name = simpledialog.askstring('New Ingredient', 'Ingredient name:', parent=root)
        if not name or not name.strip():
            return
        name = name.strip().lower()
        if name in database:
            messagebox.showinfo('Ingredient', 'Already exists. Use Update instead.')
            return
        edit_values(name, {})

    def update():
        name = selected_name()
        if name is not None:
            edit_values(name, database[name])

    def remove():
        name = selected_name()
        if name is not None and messagebox.askyesno('Remove', 'Remove ' + name + '?'):
            del database[name]
            save_data('nutrition_data.json', database)
            refresh()

    items.bind('<<ListboxSelect>>', view)
    button(body, 'Search / Show All', refresh)
    row = tk.Frame(body, bg=BG)
    row.pack(fill='x', padx=12)
    for text, command in [('Add', add), ('Update', update), ('Remove', remove)]:
        action = tk.Button(row, text=text, command=command, bg=ACCENT, fg=FG, relief='flat')
        icon_names = {'Add': 'Add', 'Update': 'Edit', 'Remove': 'Delete'}
        add_icon(action, icon_names[text]).pack(side='left', expand=True, fill='x', padx=2)
    button(body, 'Back to Nutrition', show_nutrition)
    refresh()



def show_recommendations():
    clear_page()
    heading('Explore Recipes', 'Find recipes containing a chosen ingredient.')
    query = tk.StringVar()
    form = tk.Frame(body, bg=BG)
    form.pack(fill='x', padx=16)
    form_row(form, 0, 'Ingredient')
    tk.Entry(form, textvariable=query).grid(row=0, column=2, sticky='ew')
    results = tk.Frame(body, bg=BG)

    def search():
        for widget in results.winfo_children():
            widget.destroy()
        keyword = query.get().strip().lower()
        if not keyword:
            label(results, 'Enter an ingredient name first.', True)
            return
        recipes = load_recipes()
        names = []
        for name in recipes:
            recipe = recipes[name]
            for item in recipe.get('dry', []) + recipe.get('liquid', []):
                if keyword in item['name'].lower():
                    names.append(name)
                    break
        label(results, str(len(names)) + ' matching recipes. Showing up to 4.', True)
        for name in names[:4]:
            card = tk.Frame(results, bg=CARD, padx=8, pady=7)
            card.pack(fill='x', padx=12, pady=4)
            photo = tk.Label(card, bg=CARD, text='No photo', fg=MUTED)
            photo.pack(side='left', padx=(0, 10))
            recipe_photo(photo, recipes[name], 100, 65)
            tk.Label(card, text=name, bg=CARD, fg=FG, font=('Arial', 11, 'bold'),
                     wraplength=265, justify='left').pack(anchor='w')
            tk.Label(card, text='Contains: ' + keyword, bg=CARD, fg=MUTED,
                     font=('Arial', 9)).pack(anchor='w')

    button(body, 'Find Recipes', search).config(bg=DARK, fg=WHITE)
    results.pack(fill='both', expand=True)
    button(body, 'Back to Nutrition', show_nutrition)
    highlight_nav('Nutrition')



def change_planner_month(direction):
    year = planner_year.get()
    month = planner_month.get() + direction
    if month == 13:
        year += 1
        month = 1
    elif month == 0:
        year -= 1
        month = 12
    planner_year.set(year)
    planner_month.set(month)
    show_planner()


def previous_month():
    change_planner_month(-1)


def next_month():
    change_planner_month(1)


def day_button_command(period):

    def open_day():
        edit_planner_day(period)
    return open_day


def show_planner():
    clear_page()
    heading('Meal Planner', 'View the whole month. Click any date to add, change or remove its meals.')
    year = planner_year.get()
    month = planner_month.get()
    toolbar = tk.Frame(body, bg=BG)
    toolbar.pack(fill='x', padx=16, pady=8)
    previous = tk.Button(toolbar, text='Previous', command=previous_month, bg=CARD, fg=FG,
                         relief='flat', padx=12, pady=5)
    add_icon(previous, 'Previous').pack(side='left')
    following = tk.Button(toolbar, text='Next', command=next_month, bg=CARD, fg=FG,
                          relief='flat', padx=12, pady=5)
    add_icon(following, 'Next', compound='right').pack(side='right')
    tk.Label(toolbar, text=calendar.month_name[month] + ' ' + str(year), bg=BG, fg=FG,
             font=('Arial', 16, 'bold')).pack()
    meals_by_day = month_meals(load_plans(), year, month)
    grid = tk.Frame(body, bg=BG)
    grid.pack(fill='both', expand=True, padx=16, pady=(0, 8))
    weekdays = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
    for column in range(7):
        grid.columnconfigure(column, weight=1, uniform='day')
        tk.Label(grid, text=weekdays[column], bg=DARK, fg=WHITE,
                 font=('Arial', 10, 'bold'), pady=5).grid(row=0, column=column, sticky='ew', padx=1)
    weeks = calendar.monthcalendar(year, month)
    for row in range(len(weeks)):
        grid.rowconfigure(row+1, weight=1, uniform='week')
        for column in range(7):
            day = weeks[row][column]
            card = tk.Frame(grid, bg=CARD if day else BG, padx=5, pady=3)
            card.grid(row=row+1, column=column, sticky='nsew', padx=1, pady=2)
            card.grid_propagate(False)
            if day == 0:
                continue
            period = str(year) + '-' + format(month, '02d') + '-' + format(day, '02d')
            tk.Button(card, text=format(day, '02d'), command=day_button_command(period),
                      bg=ACCENT if day in meals_by_day else CARD, fg=FG, relief='flat',
                      font=('Arial', 10, 'bold'), anchor='w', padx=4).grid(row=0, column=0, columnspan=3, sticky='ew')
            card.columnconfigure(2, weight=1)
            day_meals = meals_by_day.get(day, {})
            for index in range(3):
                meal = MEALS[index]
                name = day_meals.get(meal, '—')

                tk.Label(card, text=meal[0], bg=CARD, fg=MUTED, font=('Arial', 9, 'bold')).grid(row=index+1, column=0, sticky='nw')
                tk.Label(card, text=':', bg=CARD, fg=MUTED, font=('Arial', 9)).grid(row=index+1, column=1, sticky='nw', padx=(2, 3))
                tk.Label(card, text=name, bg=CARD, fg=FG, font=('Arial', 9), anchor='w',
                         justify='left', wraplength=110).grid(row=index+1, column=2, sticky='nw')
    label(body, 'B : Breakfast     L : Lunch     D : Dinner     — : Not scheduled', True)
    highlight_nav('Planner')


def edit_planner_day(period):

    planner_date.set(display_date(period))
    window = tk.Toplevel(root)
    window.title('Edit Meal Plan')
    window.configure(bg=BG)
    window.geometry('450x580')
    window.transient(root)
    tk.Label(window, text=planner_date.get(), font=('Arial', 19, 'bold'), bg=BG, fg=FG).pack(pady=(15, 4))
    label(window, 'Select one recipe for each meal. Leave blank to remove a meal.', True)
    recipes = load_recipes()
    selections = {}
    photos = {}
    day_meals = {}
    for plan in filter_plans(load_plans(), 'Daily', period, 'All Meals'):
        day_meals[plan['meal_type']] = plan['recipe']

    def refresh_photos(event=None):
        for meal in MEALS:
            recipe_photo(photos[meal], recipes.get(selections[meal].get(), {}), 95, 65)

    for meal in MEALS:
        card = tk.Frame(window, bg=CARD, padx=10, pady=10)
        card.pack(fill='x', padx=14, pady=5)
        photo = tk.Label(card, bg=CARD, fg=MUTED, text='No photo')
        photo.pack(side='left', padx=(0, 10))
        photos[meal] = photo
        meal_label = tk.Label(card, text=meal, bg=CARD, fg=FG, font=('Arial', 11, 'bold'))
        add_icon(meal_label, meal).pack(anchor='w')
        variable = tk.StringVar(window, value=day_meals.get(meal, ''))
        choice = ttk.Combobox(card, textvariable=variable, values=[''] + sorted(recipes.keys()), state='readonly')
        choice.pack(fill='x', pady=4)
        choice.bind('<<ComboboxSelected>>', refresh_photos)
        selections[meal] = variable

    def save_plan():
        chosen = {}
        for meal in MEALS:
            chosen[meal] = selections[meal].get()
            if chosen[meal] and chosen[meal] not in load_recipes():
                messagebox.showerror('Recipe', 'Recipe not found: ' + chosen[meal], parent=window)
                return
        save_data('meal_plans.json', update_plans(load_plans(), period, chosen))
        window.destroy()
        show_planner()

    def remove_plan():
        if messagebox.askyesno('Remove', 'Remove all meals for this date?', parent=window):
            save_data('meal_plans.json', update_plans(load_plans(), period,
                      {'Breakfast': '', 'Lunch': '', 'Dinner': ''}))
            window.destroy()
            show_planner()

    def view_nutrition():
        window.destroy()
        filter_mode.set('Daily')
        filter_period.set(display_date(period))
        filter_meal.set('All Meals')
        show_nutrition()
        apply_filter()

    button(window, 'Save Meal Plan', save_plan).config(bg=DARK, fg=WHITE)
    button(window, 'Remove Meals for Selected Date', remove_plan)
    button(window, 'View Saved Recipe Nutrition', view_nutrition)
    button(window, 'Cancel', window.destroy)
    refresh_photos()



def reserved_page():
    messagebox.showinfo('Ctrl + Cook', 'Reserved for group integration.')


def highlight_nav(active):
    if active == 'Planner':
        root.minsize(1000, 760)
        root.geometry('1100x850')
    else:
        root.minsize(450, 760)
        root.geometry('480x780')
    for name in nav_buttons:
        colour = '#EAD8C4' if name == active else BG
        variant = 'active' if name == active else 'muted'
        text_colour = FG if name == active else MUTED
        nav_buttons[name].config(bg=colour, fg=text_colour, activebackground='#EAD8C4',
                                 activeforeground=FG)
        add_icon(nav_buttons[name], name, variant, 'top')


def main():
    global root, body, nav_buttons, filter_mode, filter_period, filter_meal, planner_date, planner_year, planner_month
    root = tk.Tk()
    root.title('Ctrl + Cook')
    root.geometry('480x780')
    root.minsize(450, 760)
    root.configure(bg=BG)

    root.option_add('*Entry.background', FIELD)
    root.option_add('*Entry.foreground', FG)
    root.option_add('*Listbox.background', FIELD)
    root.option_add('*Listbox.foreground', FG)
    root.option_add('*selectBackground', ACCENT)
    root.option_add('*selectForeground', FG)
    root.option_add('*highlightBackground', BORDER)
    root.option_add('*highlightColor', DARK)
    root.option_add('*Button.activeBackground', ACCENT)
    root.option_add('*Button.activeForeground', FG)
    root.option_add('*TCombobox*Listbox.background', FIELD)
    root.option_add('*TCombobox*Listbox.foreground', FG)
    style = ttk.Style(root)
    style.theme_use('clam')
    style.configure('TCombobox', fieldbackground=FIELD, background=CARD,
                    foreground=FG, arrowcolor=DARK, bordercolor=BORDER,
                    lightcolor=FIELD, darkcolor=BORDER, padding=4)
    style.map('TCombobox', fieldbackground=[('readonly', FIELD)],
              foreground=[('readonly', FG)], background=[('active', ACCENT),
              ('readonly', CARD)], selectbackground=[('readonly', FIELD)],
              selectforeground=[('readonly', FG)])
    filter_mode = tk.StringVar(value='Daily')

    filter_period = tk.StringVar(value='01-11-2026')
    filter_meal = tk.StringVar(value='All Meals')
    planner_date = tk.StringVar(value='01-11-2026')
    planner_year = tk.IntVar(value=2026)
    planner_month = tk.IntVar(value=11)
    nav = tk.Frame(root, bg=CARD)
    nav.pack(side='bottom', fill='x')
    nav_buttons = {}
    for name, command in [('Recipes', show_recipes), ('Tags', reserved_page), ('Planner', show_planner),
                          ('Nutrition', show_nutrition), ('Share', reserved_page)]:
        widget = tk.Button(nav, text=name, command=command, bg=BG, fg=FG,
                           relief='flat', pady=7, font=('Arial', 9), bd=0)
        add_icon(widget, name, 'muted', 'top')
        nav.columnconfigure(len(nav_buttons), weight=1, uniform='nav')
        widget.grid(row=0, column=len(nav_buttons), sticky='nsew', padx=1, pady=2)
        nav_buttons[name] = widget
    body = tk.Frame(root, bg=BG)
    body.pack(fill='both', expand=True)
    show_nutrition()
    root.mainloop()


if __name__ == '__main__':
    main()
