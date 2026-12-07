Мodified template.py:
1. Added function palette() returns a set of colors for the active theme:
    • dark (#09090B / #121214) or 
    • light (#F4F4F5 / #FFFFFF).
All widgets take colors from it, and not from hidden values.
2. Added Switches the theme at the bottom of the sidebar (moon and sun icons around it). function toggle_theme() is triggered on a click (switch theme): the page is changing.theme_mode, the interface is rebuilt via build().
3. for State preservation  before reassembling, current tasks and the text of notes from live controls (refs dictionary) are read, and during assembly they are restored. So switching the theme will not "eat" the entered data.
4. task_list now has scroll=ft.ScrollMode.AUTO — the long list of tasks no longer bursts the card, but scrolls.
<img width="1158" height="1421" alt="34  Предложил своё решение (изменение в коде Python)" src="https://github.com/user-attachments/assets/052325b0-03a5-47e1-b355-1f428106ad13" />
