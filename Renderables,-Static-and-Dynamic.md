Renderables have to add themselves to the appropriate render queue (static or dynamic).

For dynamic, put this in your constructor:
`puppy::Renderer::getInstance()->addToRender(this);`

and this in your destructor (or when hiding)
`puppy::Renderer::getInstance()->removeFromRender(this);`


For static, put this in start:
`//Transform into world space
            puppy::StaticRenderables::putInWorldSpace(verts, 6, getTransform().getWorldTransform());

            puppy::StaticRenderables::getInstance()->addToRender(this, m_tex, verts, 6);`

and this in the destructor:
`puppy::StaticRenderables::getInstance()->removeFromRender(this, m_tex);`

If you can change your texture make sure you don't change it after you are added to static! Do this for set texture:
`void QuadRenderable::setTexture(const char* p_pathToTex)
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
    }`