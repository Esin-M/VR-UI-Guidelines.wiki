<html>
<body>
<!--StartFragment--><h1 class="text-2xl font-bold mt-1 text-text-100" level="1">General VR Design &amp; UI/UX Principles</h1>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">1. Oculus Rift, Leap Motion, Unity3D Manufacturers' Guidelines (Adapted from [1])</h2>
<p class="whitespace-normal break-words">1.1. Use depth tips like parallax effect of movement, relative scales and lighting effects to create immersive GUIs.</p>
<p class="whitespace-normal break-words">1.2. Position frequently viewed UI elements (e.g., menus) within a comfortable viewing distance - 0.5–1 meter from the user's view.</p>
<p class="whitespace-normal break-words">1.3. Integrate GUI elements into the virtual environment or character. For example, weapon selection by grabbing a virtual backpack or holster.</p>
<p class="whitespace-normal break-words">1.4. Avoid content in peripheral areas. Reduce neck strain with experiences that reward (but don't require) a significant degree of observation of the user's surroundings. It is also possible to restrict content that requires more time to focus to the center of vision, while content that requires less attention can be arranged in the peripheral areas of vision.</p>
<p class="whitespace-normal break-words">1.5. Avoid placing content in peripheral areas. Restrict content that requires more time to focus on the center of vision, while content that requires less attention can be arranged in the peripheral areas of vision.</p>
<p class="whitespace-normal break-words">1.6. Display text in UI in a size comfortable enough to be easily readable.</p>
<p class="whitespace-normal break-words">1.7. Use gesture-activated wearable menus instead of static ones, as they occupy less space and help achieve a stronger sense of immersion.</p>
<p class="whitespace-normal break-words">1.8. Place the GUI in a way that surrounds the user to help with reading</p>
<p class="whitespace-normal break-words">1.9. Provide visual feedback on interactive elements, like hand shadows or hover effects.</p>
<p class="whitespace-normal break-words">1.10. Ensure interactive elements are adequately spaced and sized to make the interaction easy and avoid accidental selections.</p>
<p class="whitespace-normal break-words">1.11. Prevent hand occlusion of the UI by using transparency or adjusting element size so they are easily seen around the user's hands.</p>
<p class="whitespace-normal break-words">1.12. Avoid pinning UIs to the user's view to prevent discomfort; if necessary, implement delayed following behavior.</p>
<pre class="font-styrene border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Feature | Description | Oculus | Unity | Leap Motion
-- | -- | -- | -- | --
Include depth cues |   | x | x |  
Comfortable viewing distance | 0.5m to 1m |   |   |  
Integrate interface into the user's surroundings or avatar |   | x | x |  
Use clear and legible text in the UI |   | x | x |  
Surround the user with the interface |   | x | x |  
Provide visual feedback on interactive elements |   | x |   |  
Implement wearable menus |   | x |   |  
Maintain appropriate size and spacing for interactive elements |   | x |   |  
Avoid pinning the UI in front of the user |   | x |   |  
Keep content out of peripheral areas |   | x |   |  
Ensure virtual hands don't block important interface elements |   | x |   |  

</pre>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">10. Design Recommendations UI Design (Adapted from [10])</h2>
<p class="whitespace-normal break-words">10.1. Design interactions by aligning the dimensionality of the input device with the virtual task. For example, 3D input devices like in-air controllers work best for 3D tasks such as pointing or grasping, while 2D tasks like typing or clicking are better suited to in-position widgets, button-based interfaces, or other constrained designs to ensure more intuitive use.</p>
<p class="whitespace-normal break-words">10.2. To prevent frustration or distraction, limit unnecessary motion by reducing degrees of freedom. For instance, when performing a 2D task using a 3D controller, constrain the interaction to a single plane or axis to improve effectiveness.</p>
<p class="whitespace-normal break-words">10.3. There is no best solution for VR interaction. The most effective technique depends on the task. It is important to assess the requirements and choose suitable or hybrid methods, such as combining in-air controllers for selection with voice commands for text input.</p><!--EndFragment-->
</body>
</html>