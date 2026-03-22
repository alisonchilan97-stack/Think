# Think
# Importamos las librerías necesarias
import tkinter as tk                      # Para la interfaz gráfica
from tkinter import ttk, messagebox       # Componentes modernos y mensajes
from tkcalendar import DateEntry          # Selector de fechas (DatePicker)
import json                               # Para guardar datos en archivo
import os                                 # Para verificar si existe el archivo
import re                                 # Para validar formato de hora

# Nombre del archivo donde se guardarán los eventos
ARCHIVO = "eventos.json"

# -------------------------------
# FUNCIONES DE ARCHIVO
# -------------------------------

def guardar_datos():
    """
    Guarda todos los eventos del TreeView en un archivo JSON.
    """
    datos = []

    # Recorre cada fila de la tabla
    for item in tree.get_children():
        # Obtiene los valores de cada fila (fecha, hora, descripción)
        datos.append(tree.item(item)["values"])

    # Guarda los datos en formato JSON
    with open(ARCHIVO, "w") as f:
        json.dump(datos, f)


def cargar_datos():
    """
    Carga los eventos guardados en el archivo JSON al iniciar la app.
    """
    if os.path.exists(ARCHIVO):  # Verifica si el archivo existe
        with open(ARCHIVO, "r") as f:
            datos = json.load(f)

            # Inserta cada evento en la tabla
            for evento in datos:
                tree.insert("", "end", values=evento)


# -------------------------------
# VALIDAR HORA
# -------------------------------

def validar_hora(hora):
    """
    Verifica que la hora tenga formato correcto (HH:MM)
    Ejemplo válido: 14:30
    """
    return re.match(r"^([01]\d|2[0-3]):([0-5]\d)$", hora)


# -------------------------------
# FUNCIONES PRINCIPALES
# -------------------------------

def agregar_evento():
    """
    Agrega un nuevo evento a la tabla.
    """

    # Obtener datos de los campos
    fecha = entry_fecha.get()
    hora = entry_hora.get()
    descripcion = entry_descripcion.get()

    # Validar que no estén vacíos
    if not fecha or not hora or not descripcion:
        messagebox.showwarning("Error", "Campos obligatorios")
        return

    # Validar formato de hora
    if not validar_hora(hora):
        messagebox.showerror("Error", "Hora inválida (HH:MM)")
        return

    # Insertar el evento en la tabla
    tree.insert("", "end", values=(fecha, hora, descripcion))

    # Guardar automáticamente
    guardar_datos()

    # Limpiar campos de entrada
    entry_hora.delete(0, tk.END)
    entry_descripcion.delete(0, tk.END)


def eliminar_evento():
    """
    Elimina el evento seleccionado de la tabla.
    """

    seleccionado = tree.selection()

    # Verifica que haya algo seleccionado
    if not seleccionado:
        messagebox.showwarning("Error", "Selecciona un evento")
        return

    # Confirmación antes de eliminar
    if messagebox.askyesno("Confirmar", "¿Eliminar evento?"):
        tree.delete(seleccionado)  # Elimina el evento
        guardar_datos()            # Actualiza archivo


def editar_evento():
    """
    Permite editar un evento:
    - Carga los datos en los campos
    - Elimina el evento original
    """

    seleccionado = tree.selection()

    if not seleccionado:
        messagebox.showwarning("Error", "Selecciona un evento")
        return

    # Obtener datos del evento seleccionado
    item = tree.item(seleccionado)
    fecha, hora, descripcion = item["values"]

    # Cargar datos en los campos de entrada
    entry_fecha.set_date(fecha)
    entry_hora.delete(0, tk.END)
    entry_hora.insert(0, hora)
    entry_descripcion.delete(0, tk.END)
    entry_descripcion.insert(0, descripcion)

    # Eliminar el evento viejo (se reemplazará)
    tree.delete(seleccionado)
    guardar_datos()


# -------------------------------
# MODO OSCURO
# -------------------------------

modo_oscuro = False  # Variable para controlar el tema

def cambiar_tema():
    """
    Cambia entre modo claro y oscuro.
    """

    global modo_oscuro

    if not modo_oscuro:
        # Activar modo oscuro
        ventana.configure(bg="#1e1e1e")
        titulo.config(bg="#1e1e1e", fg="white")
        frame_form.config(bg="#1e1e1e", fg="white")
        frame_botones.config(bg="#1e1e1e")
        modo_oscuro = True
    else:
        # Volver a modo claro
        ventana.configure(bg="#f4f6f8")
        titulo.config(bg="#f4f6f8", fg="#333")
        frame_form.config(bg="#f4f6f8", fg="black")
        frame_botones.config(bg="#f4f6f8")
        modo_oscuro = False


# -------------------------------
# CREACIÓN DE LA INTERFAZ
# -------------------------------

# Crear ventana principal
ventana = tk.Tk()
ventana.title("Agenda Pro")
ventana.geometry("750x500")
ventana.configure(bg="#f4f6f8")

# Estilo moderno
style = ttk.Style()
style.theme_use("clam")

# -------------------------------
# TÍTULO
# -------------------------------
titulo = tk.Label(
    ventana,
    text="📅 Agenda Profesional",
    font=("Arial", 18, "bold"),
    bg="#f4f6f8",
    fg="#333"
)
titulo.pack(pady=10)

# -------------------------------
# TABLA DE EVENTOS
# -------------------------------
frame_lista = tk.Frame(ventana)
frame_lista.pack(fill="both", expand=True, padx=20)

tree = ttk.Treeview(
    frame_lista,
    columns=("Fecha", "Hora", "Descripción"),
    show="headings"
)

# Configurar columnas
for col in ("Fecha", "Hora", "Descripción"):
    tree.heading(col, text=col)
    tree.column(col, anchor="center")

tree.pack(fill="both", expand=True)

# Scroll vertical
scroll = ttk.Scrollbar(frame_lista, command=tree.yview)
tree.configure(yscroll=scroll.set)
scroll.pack(side="right", fill="y")

# -------------------------------
# FORMULARIO DE ENTRADA
# -------------------------------
frame_form = tk.LabelFrame(ventana, text="Nuevo Evento", bg="#f4f6f8")
frame_form.pack(fill="x", padx=20, pady=10)

# Fecha
tk.Label(frame_form, text="Fecha:", bg="#f4f6f8").grid(row=0, column=0)
entry_fecha = DateEntry(frame_form)
entry_fecha.grid(row=0, column=1)

# Hora
tk.Label(frame_form, text="Hora:", bg="#f4f6f8").grid(row=0, column=2)
entry_hora = ttk.Entry(frame_form)
entry_hora.grid(row=0, column=3)

# Descripción
tk.Label(frame_form, text="Descripción:", bg="#f4f6f8").grid(row=1, column=0)
entry_descripcion = ttk.Entry(frame_form, width=40)
entry_descripcion.grid(row=1, column=1, columnspan=3)

# -------------------------------
# BOTONES
# -------------------------------
frame_botones = tk.Frame(ventana, bg="#f4f6f8")
frame_botones.pack(pady=10)

ttk.Button(frame_botones, text="➕ Agregar", command=agregar_evento).grid(row=0, column=0, padx=5)
ttk.Button(frame_botones, text="✏️ Editar", command=editar_evento).grid(row=0, column=1, padx=5)
ttk.Button(frame_botones, text="🗑 Eliminar", command=eliminar_evento).grid(row=0, column=2, padx=5)
ttk.Button(frame_botones, text="🌙 Tema", command=cambiar_tema).grid(row=0, column=3, padx=5)
ttk.Button(frame_botones, text="❌ Salir", command=ventana.quit).grid(row=0, column=4, padx=5)

# -------------------------------
# CARGAR DATOS AL INICIAR
# -------------------------------
cargar_datos()

# Iniciar aplicación
ventana.mainloop()
