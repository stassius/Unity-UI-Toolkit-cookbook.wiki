To set up the transition properties (easing and duration) for the visual element, use this:
```C#
    [SerializeField] private float _transitionDuration;
    [SerializeField] private EasingMode _easing;

    public void AddTransitionProperties(VisualElement element)
    {
      List<TimeValue> durationValues = new List<TimeValue>() { new TimeValue(_transitionDuration, TimeUnit.Second) };
      StyleList<EasingFunction> easingValues = new StyleList<EasingFunction>(new List<EasingFunction> { new EasingFunction(_easing) });
      element.style.transitionDuration = durationValues;
      element.style.transitionTimingFunction = easingValues;
    }
```