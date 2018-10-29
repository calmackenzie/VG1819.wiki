GameObjects and Components can be enabled or disabled with the method "setEnabled()".

Disabling/enabling a GameObject disables/enables all of its components and all of its children.
Disabling a Component does the following:
- Stops it from updating
- Removes it from start() if it has yet to be started
- Calls an overridable method, onDisable() or onEnable, respectively.

### Using onEnable() and onDisable()

First, override the methods in your component.
```
virtual void onDisabled() override;
virtual void onEnabled() override;
```
The methods are protected in K_Component, so yours can be public or private (I recommend private).

You can use these methods to hide renderables, or stop some other functionality of a component.
**You do not have to use these methods to stop update being called! That is done automatically.  If your component works by simply doing something in update (like the camera controls) then you do not have to do anything!**

Here is an example from QuadRenderable:
```
        void QuadRenderable::onDisabled()
	{
		if (m_isStatic)
		{
			puppy::StaticRenderables::getInstance()->removeFromRender(this, m_tex);
		}
		else
		{
			puppy::Renderer::getInstance()->removeFromRender(this);
		}
	}

	void QuadRenderable::onEnabled()
	{
		if (m_isStatic)
		{
			addToStaticRender();
		}
		else
		{
			puppy::Renderer::getInstance()->addToRender(this);
		}
	}

        QuadRenderable::~QuadRenderable()
	{
		if (!m_isStatic)
		{
			delete m_mat;
			if (--sm_instances == 0)
			{
				delete sm_vao;
			}

			if (m_isEnabled)
			{
				puppy::Renderer::getInstance()->removeFromRender(this);
			}
		}
		else
		{
			if (m_isEnabled)
			{
				puppy::StaticRenderables::getInstance()->removeFromRender(this, m_tex);
			}
			
			delete m_tex;
		}
	}
```