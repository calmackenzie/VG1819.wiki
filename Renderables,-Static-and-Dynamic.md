**_This article needs improving! (Will add more info later - Callum)_**

Renderables have to add themselves to the appropriate render queue (static or dynamic).

For dynamic, put this in your constructor:
```puppy::Renderer::getInstance()->addToRender(this);```

and this in your destructor (or when hiding)
```puppy::Renderer::getInstance()->removeFromRender(this);```


For static, put this in start:
```
//Transform into world space
puppy::StaticRenderables::putInWorldSpace(verts, 6, getTransform().getWorldTransform());
//Add to the queue
puppy::StaticRenderables::getInstance()->addToRender(this, m_tex, verts, 6);
```
Where `verts` is an array of vertices (only TexturedVertex supported right now), `6` is the number of vertices in the array, and `m_tex` is the texture to render with. 


Put this in the destructor to clean up after yourself:
```
puppy::StaticRenderables::getInstance()->removeFromRender(this, m_tex);
```

If you can change your texture make sure you don't change it after you are added to static! Here is an example for set texture:
```
void QuadRenderable::setTexture(const char* p_pathToTex)
    {
        if (!m_isStatic)
        {
            m_mat->setTexture(p_pathToTex);
        }
        else if(!m_hasStarted)
        {
            delete m_tex;
            m_tex = new puppy::Texture(p_pathToTex);
        }
    }
```
Another option is to remove yourself from the static renderables with your old texture and then re-add yourself with the new texture.
```
void QuadRenderable::setTexture(const char* p_pathToTex)
    {
        if (!m_isStatic)
        {
            m_mat->setTexture(p_pathToTex);
        }
        else if(!m_hasStarted)
        {
            // Not tested !
            puppy::StaticRenderables::getInstance()->removeFromRender(this, m_tex);
            delete m_tex;
            
            m_tex = new puppy::Texture(p_pathToTex);
            puppy::TexturedVertex verts[] = { ... };
            puppy::StaticRenderables::putInWorldSpace(verts, 6, getTransform().getWorldTransform());
            puppy::StaticRenderables::getInstance()->addToRender(this, m_tex, verts, 6);     
        }
    }
```
Note that if your transform has changed between additions to static renderables, then the renderable will appear differently!!