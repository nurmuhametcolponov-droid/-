from moviepy.editor import *

# --- Список фонов и персонажей ---
backgrounds = [
    "forest.png",          # Кадр 1
    "forest_center.png",   # Кадр 2
    "river.png",           # Кадр 3
    "mountain.png",        # Кадр 4
    "mountain_top.png"     # Кадр 5
]

characters = [
    "bars.png",           # Кадр 1
    "bars.png",           # Кадр 2
    "bars_cat.png",       # Кадр 3
    "bars_cat.png",       # Кадр 4
    "bars_cat.png"        # Кадр 5
]

texts = [
    "Барстын керемет окуясы",               # Кадр 1
    "Барс күчтүү жана акылдуу",            # Кадр 2
    "Салам, мен Барс!\nСалам! Мен Сен!",    # Кадр 3
    "Достук жана эрдик – күчүбүз!",        # Кадр 4
    "Барстын окуясы уланат…"               # Кадр 5
]

durations = [5, 5, 10, 5, 5]  # Длительность каждого кадра в секундах

clips = []

for i in range(len(backgrounds)):
    bg = ImageClip(backgrounds[i]).set_duration(durations[i])
    char = ImageClip(characters[i]).set_duration(durations[i]).resize(0.5).set_position(("center","bottom"))
    
    txt = TextClip(texts[i], fontsize=40, color='white', font='Arial-Bold', method='caption', size=(bg.w*0.8, None))
    txt = txt.set_duration(durations[i]).set_position(("center","top"))
    
    clip = CompositeVideoClip([bg, char, txt])
    clips.append(clip)

final_video = concatenate_videoclips(clips)

# --- Добавляем музыку (длина = сумма всех кадров) ---
final_video = final_video.set_audio(AudioFileClip("magical_background.mp3").subclip(0, sum(durations)))

# --- Экспорт финального видео ---
final_video.write_videofile("bars_story.mp4", fps=24)# -
Мультфильм 
final_video = final_video.set_audio(AudioFileClip("magical_background.mp3").subclip(0, sum(durations)))
