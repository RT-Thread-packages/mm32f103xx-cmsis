from building import *

cwd = GetCurrentDir()

src = []
CPPPATH = [
    cwd + '/CMSIS/KEIL_CORE',
]

group = DefineGroup('CMSIS', src, depend = ['PKG_USING_MM32F103XX_CMSIS'], CPPPATH = CPPPATH)

Return('group')
