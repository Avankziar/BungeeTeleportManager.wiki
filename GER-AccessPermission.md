# Beschreibung
AccessPermission ist ein Submechanik, die rein für den externen Zugriff vorgesehen ist.<br>
Der externe Zugriff kann dann für die Mechaniken Home, Tpa/Tp und Warp deren Befehle sperren und entsperren.<br>
Die Submechanik bedient sich Mysql und ist somit Bungeecordfähig. Damit diese Submechanik initialisiert wird, muss der config.yml (Enable.AccessPermission) Wert auf true stehen.

# Zugriff
Der Zugriff auf diese Submechanik ist die AccessPermissionHandler.class im main.java.me.avankziar.spigot.btm.assistance Package.