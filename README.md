# Jarvis-admin-ai
import AVFoundation class Jarvis {     let synth = AVSpeechSynthesizer()     func speak(_ text:String){         let u = AVSpeechUtterance(string:text)         u.voice = AVSpeechSynthesisVoice(identifier:"com.apple.ttsbundle.Daniel-compact")         u.rate = 0.5         synth.speak(u)     } }
